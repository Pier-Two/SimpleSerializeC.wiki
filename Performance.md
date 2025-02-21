# Performance

The following results were benchmarked on a MacBook Pro with an Apple M1 Pro chip and an 8-core CPU.

### Serialization

**Table 1: Serialization benchmark results (execution time in nanoseconds)**

| Function                        | Iterations | Average (ns) | Min (ns) | Max (ns)      | Std Dev (ns) | Max Elements |
|---------------------------------|------------|--------------|----------|---------------|--------------|--------------|
| ssz_serialize_uint8             | 100000     | 22.439       | 0.000    | 26333.250     | 114.472      | 1            |
| ssz_serialize_uint16            | 100000     | 17.227       | 0.000    | 20166.500     | 66.939       | 1            |
| ssz_serialize_uint32            | 100000     | 12.566       | 0.000    | 83.500        | 19.138       | 1            |
| ssz_serialize_uint64            | 100000     | 15.646       | 0.000    | 9208.500      | 35.384       | 1            |
| ssz_serialize_uint128           | 100000     | 15.205       | 0.000    | 18375.000     | 86.219       | 1            |
| ssz_serialize_uint256           | 100000     | 12.518       | 0.000    | 83.500        | 19.114       | 1            |
| ssz_serialize_boolean false     | 100000     | 12.544       | 0.000    | 83.500        | 19.127       | 1            |
| ssz_serialize_boolean true      | 100000     | 13.037       | 0.000    | 7875.000      | 31.472       | 1            |
| ssz_serialize_bitvector         | 10000      | 32895.287    | 31291.500| 134958.250    | 4409.704     | 262144       |
| ssz_serialize_bitlist           | 10000      | 86380.787    | 83375.000| 189625.000    | 7679.980     | 524288       |
| ssz_serialize_vector_uint8      | 10000      | 194.121      | 125.000  | 333.500       | 20.479       | 16384        |
| ssz_serialize_vector_uint16     | 10000      | 497.521      | 416.500  | 23666.750     | 292.044      | 16384        |
| ssz_serialize_vector_uint32     | 10000      | 988.908      | 916.500  | 20958.500     | 292.820      | 16384        |
| ssz_serialize_vector_uint64     | 10000      | 2178.454     | 1916.750 | 15625.000     | 378.794      | 16384        |
| ssz_serialize_vector_uint128    | 10000      | 5045.412     | 4125.000 | 107416.750    | 1938.287     | 16384        |
| ssz_serialize_vector_uint256    | 10000      | 4490.725     | 4125.000 | 92541.500     | 1875.092     | 8192         |
| ssz_serialize_vector_bool       | 10000      | 983.876      | 875.000  | 3250.000      | 74.812       | 65536        |
| ssz_serialize_list_uint8        | 10000      | 259.104      | 166.500  | 10333.500     | 135.452      | 16384        |
| ssz_serialize_list_uint16       | 10000      | 493.700      | 416.500  | 1208.250      | 44.760       | 16384        |
| ssz_serialize_list_uint32       | 10000      | 1029.966     | 916.500  | 93041.500     | 1056.330     | 16384        |
| ssz_serialize_list_uint64       | 10000      | 980.771      | 916.500  | 21041.750     | 311.221      | 8192         |
| ssz_serialize_list_uint128      | 10000      | 4332.813     | 4125.000 | 35416.750     | 845.343      | 16384        |
| ssz_serialize_list_uint256      | 10000      | 4638.512     | 4166.500 | 134916.750    | 2419.078     | 8192         |
| ssz_serialize_list_bool         | 10000      | 1006.250     | 916.500  | 27875.000     | 479.498      | 65536        |

Most basic integer types have very low average execution times with slight variations in the maximum values. Serialization of bitvectors and bitlists has a higher average cost reflecting the overhead of processing large bit-based structures. Vector and list types generally take longer depending on their maximum allowable size but remain within a reasonable range for each data category.

### Deserialization

**Table 2: Deserialization benchmark results (execution time in nanoseconds)**

| Function                        | Iterations | Average (ns) | Min (ns) | Max (ns)      | Std Dev (ns) | Max Elements |
|---------------------------------|------------|--------------|----------|---------------|--------------|--------------|
| ssz_deserialize_uint8           | 100000     | 13.124       | 0.000    | 8541.750      | 59.825       | 1            |
| ssz_deserialize_uint16          | 100000     | 12.798       | 0.000    | 12166.750     | 47.693       | 1            |
| ssz_deserialize_uint32          | 100000     | 12.574       | 0.000    | 83.500        | 19.144       | 1            |
| ssz_deserialize_uint64          | 100000     | 13.769       | 0.000    | 23375.000     | 110.366      | 1            |
| ssz_deserialize_uint128         | 100000     | 12.603       | 0.000    | 125.000       | 19.149       | 1            |
| ssz_deserialize_uint256         | 100000     | 14.967       | 0.000    | 42958.250     | 224.027      | 1            |
| ssz_deserialize_boolean false   | 100000     | 12.930       | 0.000    | 8166.750      | 43.828       | 1            |
| ssz_deserialize_boolean true    | 100000     | 12.842       | 0.000    | 83.500        | 19.252       | 1            |
| ssz_deserialize_bitvector       | 10000      | 34150.712    | 30541.750| 258875.000    | 10973.026    | 262144       |
| ssz_deserialize_bitlist         | 10000      | 978.962      | 833.250  | 3541.750      | 81.598       | 524288       |
| ssz_deserialize_vector_uint8    | 10000      | 383.162      | 166.750  | 64541.750     | 1613.671     | 16384        |
| ssz_deserialize_vector_uint16   | 10000      | 609.397      | 458.250  | 41750.000     | 1067.516     | 16384        |
| ssz_deserialize_vector_uint32   | 10000      | 2649.338     | 2125.000 | 42500.000     | 1999.352     | 16384        |
| ssz_deserialize_vector_uint64   | 10000      | 6567.108     | 5125.000 | 382208.250    | 6388.612     | 16384        |
| ssz_deserialize_vector_uint128  | 10000      | 11991.785    | 10375.000| 254000.000    | 6414.821     | 16384        |
| ssz_deserialize_vector_uint256  | 10000      | 13551.499    | 9916.750 | 600541.750    | 18053.754    | 8192         |
| ssz_deserialize_vector_bool     | 10000      | 27566.033    | 22541.750| 1340375.000   | 22703.719    | 65536        |
| ssz_deserialize_list_uint8      | 10000      | 253.400      | 166.500  | 149000.000    | 1581.204     | 16384        |
| ssz_deserialize_list_uint16     | 10000      | 539.233      | 416.750  | 3791.500      | 73.113       | 16384        |
| ssz_deserialize_list_uint32     | 10000      | 2994.425     | 2166.500 | 212875.000    | 4463.449     | 16384        |
| ssz_deserialize_list_uint64     | 10000      | 3882.996     | 2166.500 | 762250.000    | 11624.413    | 8192         |
| ssz_deserialize_list_uint128    | 10000      | 12907.688    | 10291.500| 1764083.250   | 22032.450    | 16384        |
| ssz_deserialize_list_uint256    | 10000      | 12074.730    | 10041.750| 1553000.000   | 19054.571    | 8192         |
| ssz_deserialize_list_bool       | 10000      | 26567.320    | 22583.250| 586083.250    | 13713.177    | 65536        |

Small fixed-size integers again show low average times with minimal deviation. Deserialization of bitvectors is more expensive compared to bitlists due to the overhead of handling large continuous bit arrays. Complex types such as vectors and lists see increased variability in max times when data sizes grow significantly.

### Merkleization

**Table 3: Merkleization benchmark results (execution time in nanoseconds)**

| Function                        | Iterations | Average (ns) | Min (ns) | Max (ns)      | Std Dev (ns) | Max Elements |
|---------------------------------|------------|--------------|----------|---------------|--------------|--------------|
| ssz_merkleize                   | 10000      | 54498.696    | 49000.000| 988875.000    | 25346.329    | 64           |
| ssz_pack                        | 10000      | 14.208       | 0.000    | 125.000       | 20.316       | 64           |
| ssz_pack_bits                   | 10000      | 149.042      | 83.250   | 28708.500     | 436.406      | 1024         |
| ssz_mix_in_length               | 10000      | 829.609      | 750.000  | 20083.500     | 250.217      | 1            |
| ssz_mix_in_selector             | 10000      | 853.184      | 708.250  | 25583.250     | 606.369      | 1            |

Merkleization shows significantly higher overhead when dealing with tree hashing of up to 64 elements. Packing operations are very fast reflecting minimal data handling and no intensive hashing. Mixing in length or selector adds moderate overhead compared to simple packing but remains low relative to full Merkleization.