SEND - Spend Transaction

OP_RETURN 534c5000 01 53454e44 da9162f12608029a8d6b015fc06d632937e7611f840c6c61416fefe97d4328de 002386f26fc10000 013fbe85edc8d8f0

| SLP OP_return field | value | byte | Hex |
| ------------- | ------------- | ------------- | ------------- |
| lokad_id  | 'SLP\x00' ascii  | 4 | 534c5000 |
| token_type | 1 integer | 1 | 01 |
| transaction_type | 'SEND' ascii | 4 | 53454e44 |
| token_id | 'da9162f12608029a8d6b015fc06d632937e7611f840c6c61416fefe97d4328de' utf-8 | < ScriptPubKey length restriction (223 bytes at the time of this writing) | da9162f12608029a8d6b015fc06d632937e7611f840c6c61416fefe97d4328de |
| token_output_quantity1 | 10000000000000000 integer | 8 | 002386f26fc10000 |
| token_output_quantity2 | 89999999999990000 integer | 8 | 013fbe85edc8d8f0 |
| ... |  |  |  |
| token_output_quantity19 |  |  |  |