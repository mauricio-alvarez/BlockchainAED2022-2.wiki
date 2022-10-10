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
|add_transaction( )|O(n) + O(j)*O(k)|
|mine( )|O(j)*O(k)|
|calculate_hash( )|O(k)|

O(k): Complejidad de algoritmo sha-256  
O(j): Complejidad del cálculo del valor nonce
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
|IsValid( )| O(n)|
|hash( )| O(1) |
|value( )| O(1) |
|IsLeaf( )| O(1) |
|Build( )| O(n) |
|GetValues_( )| O(n) |
|GetAllValues( )| O(n) |