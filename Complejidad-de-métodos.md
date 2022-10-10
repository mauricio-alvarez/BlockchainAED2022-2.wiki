## Transaccion
|Método|Complejidad|
|-----------|-----------------|
|get( )       | O(1) |
## Block
|Método|Complejidad|
|-----------|-----------------|
|get_hash( )| O(1) |
|get_prev_hash( )|O(1) |
|get_transactions( )|O(n) |
|get_nonce( )|O(1) |
|get_size( )|O(1) |
|get_merkleroot( )|O(1) |
|set_precision( )|O(1) |
|set_max_transaction( )|O(1) |
|set_prev_hash( )|O(1) |
|add_transaction( )|O(n + log(n)) |
|mine( )|O() |
|calculate_hash( )|O(k) - Complejidad de algoritmo sha-256|
## BlockChain
|Método|Complejidad|
|-----------|-----------------|
|insert( )|O() |
|modify( )|O() |
|add_block( )|O() |
|print_chain( )|O() |
|size_block( )|O() |
## Merkle Tree
|Método|Complejidad|
|-----------|-----------------|
|IsValid( )| O() |
|hash( )| O() |
|value( )| O() |
|IsLeaf( )| O() |
|Build( )| O() |
|GetValues_( )| O() |
|GetAllValues( )| O() |