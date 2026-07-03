# STAC Item 스키마를 위한 Parquet, GeoParquet, Lakehouse 검토

## 목적

이 문서는 [ADR 0002](../adr/0002-use-variant-for-stac-metadata.md)를 `core physical column + residual VARIANT` 방향을 Parquet, GeoParquet, DuckDB Parquet reader/writer, lakehouse-style table metadata 관점에서 검토한다. 최종 STAC Item schema나 partition/sort key를 정하지 않는다.

## 확인한 사실

### Parquet 물리 구조와 metadata

- 사실: Parquet file은 row group으로 나뉘고, 각 row group은 column별 column chunk를 가진다. column chunk는 page로 나뉜다. 출처: https://github.com/apache/parquet-format/blob/master/README.md
- 사실: Parquet metadata는 file footer에 저장된다. reader는 metadata를 먼저 읽고 필요한 column chunk를 찾아 읽는다. 출처: https://parquet.apache.org/docs/file-format/
- 사실: Parquet statistics는 column chunk, column index, data page 수준에 존재할 수 있다. min/max statistics는 footer의 column sort order에 따라 해석된다. 출처: https://github.com/apache/parquet-format/blob/master/README.md
- 사실: Parquet `Statistics`에는 `min_value`, `max_value`, `null_count`, `distinct_count`, exactness flag, `nan_count` 등이 있다. `null_count`가 없는 것과 `0`인 것은 구분해야 한다. 출처: https://raw.githubusercontent.com/apache/parquet-format/master/src/main/thrift/parquet.thrift
- 사실: page index는 optional metadata이며 `ColumnIndex`와 `OffsetIndex`로 구성된다. non-selective scan overhead를 피하기 위해 footer 근처에 저장된다. 출처: https://github.com/apache/parquet-format/blob/master/PageIndex.md
- 사실: Parquet bloom filter는 high-cardinality column의 predicate pushdown을 지원하기 위한 optional per-column structure다. false negative는 없다. 출처: https://github.com/apache/parquet-format/blob/master/BloomFilter.md

해석: Parquet optimization은 값이 physical column 또는 shredded typed subcolumn으로 노출되어 있을 때 가장 직접적으로 작동한다. opaque residual blob 안에 있는 값은 일반 Parquet reader가 column-level statistics, dictionary, bloom filter, page index로 pruning하기 어렵다.

### Predicate pushdown과 column pruning

- 사실: DuckDB Parquet scan은 filter pushdown과 projection pushdown을 지원한다. 출처: https://duckdb.org/docs/current/data/parquet/overview
- 사실: DuckDB는 Parquet projection pushdown으로 필요한 column만 읽고, Parquet file에 statistics가 있으면 filter pushdown으로 file 일부를 skip할 수 있다. 출처: https://duckdb.org/docs/current/data/parquet/overview
- 사실: DuckDB Parquet tips는 row group size, parallel read, predicate pushdown, commonly filtered column 기준 sorting의 중요성을 설명한다. 출처: https://duckdb.org/docs/current/data/parquet/tips.html
- 사실: DuckDB는 Parquet를 쓸 때 row group별 min/max statistics를 작성하며, filter column으로 정렬한 뒤 쓰면 row group range가 좁아져 pruning에 유리하다. 출처: https://duckdb.org/docs/current/data/parquet/tips.html
- 사실: Apache Parquet implementation status matrix는 DuckDB가 selected column read, statistics 기반 row group pruning, bloom filter 기반 row group pruning을 지원한다고 표시한다. 다만 이 matrix는 최신성과 정확성을 별도로 확인해야 한다. 출처: https://parquet.apache.org/docs/file-format/implementationstatus/

해석: 자주 range/equality filter에 쓰이는 field는 physical column과 정렬된 row group을 통해 가장 직접적으로 Parquet pruning 이점을 얻는다. residual 안에 숨기는 선택은 반드시 측정으로 검증해야 한다.

더 확인할 점: DuckDB writer가 page index와 bloom filter를 어떤 옵션으로 쓰고 읽는지, 그리고 실제 target version에서 query plan에 반영되는지 확인해야 한다.

### Nested column pruning

- 사실: Parquet는 Dremel-style encoding으로 nested structure를 표현한다. definition level은 optional field의 defined 정도를, repetition level은 repeated field boundary를 나타낸다. 출처: https://github.com/apache/parquet-format/blob/master/README.md
- 사실: nested leaf value는 Parquet column path로 저장될 수 있으므로, `STRUCT`/`LIST`도 물리적으로는 leaf column을 만들 수 있다. 하지만 nested field projection과 nested predicate pushdown의 정도는 engine별로 다르다.
- 사실: DuckDB Parquet overview는 projection pushdown을 설명하지만, 모든 `STRUCT`, `LIST`, `MAP` nested pruning case와 limitation을 상세히 보장하지 않는다. 출처: https://duckdb.org/docs/current/data/parquet/overview

해석: STAC `assets`, `links`, extension object를 nested `STRUCT`/`LIST`로 두는 방식은 opaque JSON보다 Parquet-native visibility가 높을 수 있다. 그러나 반복 구조, array 내부 predicate, heterogeneous schema에서는 top-level primitive column과 같은 pruning 성능을 기대하면 안 된다.

### Parquet VARIANT와 DuckDB 지원

- 사실: Apache Parquet은 `VARIANT` logical type을 정의한다. unshredded Variant는 `metadata`와 `value` binary field를 가진 group으로 표현된다. 출처: https://parquet.apache.org/docs/file-format/types/variantencoding/
- 사실: Variant shredding은 선택된 field를 typed Parquet column으로 추출한다. Parquet spec은 shredding이 columnar representation, column statistics, partial projection을 가능하게 한다고 설명한다. 출처: https://parquet.apache.org/docs/file-format/types/variantshredding/
- 사실: Parquet Variant shredding은 compatibility constraint가 있다. 같은 Variant column에 서로 다른 shredding schema가 섞이면 table-level schema 추론이 어려울 수 있다. 출처: https://parquet.apache.org/docs/file-format/types/variantshredding/
- 사실: DuckDB `VARIANT`는 typed binary data와 per-value type metadata를 사용하며, JSON보다 압축과 query performance가 낫다고 문서화되어 있다. 출처: https://duckdb.org/docs/current/sql/data_types/variant
- 사실: DuckDB는 Parquet `VARIANT` read/write와 shredding을 지원한다. write 시 첫 row group 기반 auto-shredding 또는 명시적 `SHREDDING` schema를 사용할 수 있다. 출처: https://duckdb.org/docs/current/sql/data_types/variant
- 사실: DuckDB는 Snowflake가 만든 shredded `VARIANT` Parquet file을 읽고 reconstruct할 수 있다고 문서화한다. 출처: https://duckdb.org/docs/current/sql/data_types/variant

해석: residual `VARIANT`는 하나의 선택지가 아니다. unshredded residual은 유연성을 주고, shredded residual은 특정 path를 typed column처럼 노출한다. 후자는 사실상 promotion 전략의 한 형태다.

주의할 점: 첫 row group 기반 auto-shredding은 STAC처럼 collection/extension이 heterogeneous한 데이터에서 위험하다. 뒤쪽 row group에만 등장하는 중요한 field가 shredding schema에 빠질 수 있다.

### GeoParquet와 STAC Item

- 사실: GeoParquet은 Parquet 안에 geospatial data를 저장하는 방식과 metadata를 정의한다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: GeoParquet geometry column은 Parquet schema root에 있어야 하며, struct/list/map 안에 nested될 수 없다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: GeoParquet file은 Parquet key-value metadata에 `geo` key를 포함해야 한다. 여기에는 version, primary geometry column, geometry column metadata가 들어간다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: WKB encoding의 geometry column은 Parquet `BYTE_ARRAY`여야 하며, GeoParquet은 WKB를 portability가 가장 좋은 option으로 설명한다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: GeoParquet native single-geometry-type encoding은 coordinate를 native `DOUBLE`로 저장하므로 Parquet statistics를 활용할 가능성이 더 크다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: GeoParquet `covering` metadata는 per-row bbox column을 기술할 수 있다. row group/page index bbox summary statistics를 이용해 spatial query를 빠르게 할 수 있다고 설명한다. 출처: https://geoparquet.org/releases/v1.1.0/
- 사실: GeoParquet bbox covering column은 root-level group field여야 하며, 2D는 `xmin`, `ymin`, `xmax`, `ymax` child field를 가진다. 출처: https://geoparquet.org/releases/v1.1.0/

해석: STAC Item을 GeoParquet로 호환 export하려면 geometry가 residual `VARIANT` 안에만 있어서는 부족하다. root-level geometry column과 `geo` metadata가 필요하다. spatial acceleration 목적이라면 WKB geometry만으로 충분한지, bbox covering을 별도로 둘지 검토해야 한다.

### Partitioning, sorting, lakehouse metadata

- 사실: DuckDB는 Hive partitioned Parquet path를 읽을 수 있고, partition key filter를 path pruning에 사용한다. 출처: https://duckdb.org/docs/current/data/partitioning/hive_partitioning.html
- 사실: DuckDB `COPY ... PARTITION_BY (...)`로 Hive-partitioned Parquet dataset을 쓸 수 있다. `PARTITION_BY` 자체에는 expression을 쓸 수 없으므로 query에서 materialize해야 한다. 출처: https://duckdb.org/docs/current/data/partitioning/hive_partitioning.html
- 사실: DuckDB Parquet tips는 commonly filtered column 기준 sorting이 row group min/max range를 좁혀 selective query를 개선할 수 있다고 설명한다. 출처: https://duckdb.org/docs/current/data/parquet/tips.html
- 사실: DuckLake는 data file로 Parquet를 쓰고 metadata catalog database를 사용한다. 문서는 다른 lakehouse format처럼 index, primary key, foreign key, unique, check constraint를 지원하지 않는다고 설명한다. 출처: https://ducklake.select/docs/stable/duckdb/introduction
- 사실: Iceberg는 partition value tuple과 manifest를 이용해 file pruning을 수행한다. partition transform은 source column에 기반하고, source column은 primitive여야 하며 map/list 내부 field는 안 된다. 출처: https://iceberg.apache.org/spec/#partitioning
- 사실: Iceberg manifest metrics에는 value count, null count, NaN count, lower bound, upper bound 등이 포함된다. 출처: https://iceberg.apache.org/spec/

해석: lakehouse metadata는 stable physical primitive column의 가치를 높인다. partition spec, file metric, sort order는 arbitrary residual path보다 schema field와 더 잘 결합된다. 다만 partitioning은 physical column의 대체물이 아니라 file-level coarse pruning 전략이다.

## ADR 0002에서 봐야 할 점

- Parquet/lakehouse profile에서 physical column은 projection/filter pushdown, row group statistics, partitioning, sorting, file metrics에 직접 연결된다.
- residual `VARIANT`는 flexibility boundary로 유용하지만, hot path는 promoted column이나 explicit shredding을 검토해야 한다.
- shredded `VARIANT`는 schema 설계를 없애는 마법이 아니라, 어떤 path를 typed column으로 노출할지 결정해야 하는 별도의 설계면이다.
- GeoParquet compatibility는 geometry와 bbox를 일반 metadata와 다르게 다루게 만든다. geometry root column과 bbox covering 여부를 명확히 해야 한다.
- partitioning, sorting, row group size, file size는 core physical column 결정과 별도로 다룰 수 없지만, ADR 0002에서 과하게 확정할 필요는 없다.

## 남은 질문

1. 프로젝트의 primary storage profile은 native DuckDB table인가, Parquet export인가, DuckLake/Iceberg-style lakehouse인가?
2. DuckDB target version에서 Parquet `VARIANT` read/write/shredding이 안정적으로 사용 가능한가?
3. representative STAC query에서 physical column, unshredded VARIANT, shredded VARIANT의 Parquet scan 차이는 어느 정도인가?
4. nested `STRUCT`/`LIST` field predicate가 DuckDB Parquet scan에 pushdown되는가?
5. GeoParquet export가 primary goal이라면 geometry encoding은 WKB인가, native encoding인가?
6. bbox column은 STAC top-level `bbox` 보존 목적, GeoParquet covering 목적, spatial prefilter 목적 중 무엇인가?
7. partition key 후보는 cardinality, query selectivity, small-file risk를 만족하는가?
8. sorting/clustering이 partitioning보다 나은 query profile은 무엇인가?
9. Parquet `VARIANT`와 GeoParquet 1.1 native encoding을 downstream tools가 제대로 읽는가?

## 참고 자료

- Apache Parquet file format: https://parquet.apache.org/docs/file-format/
- Apache Parquet format README: https://github.com/apache/parquet-format/blob/master/README.md
- Apache Parquet Thrift definition: https://raw.githubusercontent.com/apache/parquet-format/master/src/main/thrift/parquet.thrift
- Apache Parquet page index: https://github.com/apache/parquet-format/blob/master/PageIndex.md
- Apache Parquet bloom filters: https://github.com/apache/parquet-format/blob/master/BloomFilter.md
- Apache Parquet Variant encoding: https://parquet.apache.org/docs/file-format/types/variantencoding/
- Apache Parquet Variant shredding: https://parquet.apache.org/docs/file-format/types/variantshredding/
- Apache Parquet implementation status: https://parquet.apache.org/docs/file-format/implementationstatus/
- DuckDB Parquet overview: https://duckdb.org/docs/current/data/parquet/overview
- DuckDB Parquet tips: https://duckdb.org/docs/current/data/parquet/tips.html
- DuckDB Hive partitioning: https://duckdb.org/docs/current/data/partitioning/hive_partitioning.html
- DuckDB VARIANT type: https://duckdb.org/docs/current/sql/data_types/variant
- GeoParquet 1.1.0 specification: https://geoparquet.org/releases/v1.1.0/
- DuckLake introduction: https://ducklake.select/docs/stable/duckdb/introduction
- Apache Iceberg specification: https://iceberg.apache.org/spec/
