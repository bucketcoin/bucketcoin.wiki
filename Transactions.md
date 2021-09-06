# Structure

## General Structure

The structure of a Transaction is described in the following table:

| Field Name    | Description                                                        | Data Type |
|---------------|--------------------------------------------------------------------|-----------|
| Nonce         | The nonce of the block      | VarLong   |
| gasPrice      | The amount of Gas the sender is willing to spend (in 10e-18 units) | VarLong   |
| output_amount | Amount of the following outputs                                    | VarInt    |
| outputs       | List of output objects                                             | Output    |
| v             | Recovery ID + 2*chain_id                                           | Byte      |
| r             | Part of ECDSA Signature                                            | ByteArray |
| s             | Part of ECDSA Signature                                            | ByteArray |

## Output Structure

Each Output looks as following:

| Field Name  | Description                                              | Data Type |
|-------------|----------------------------------------------------------|-----------|
| recipient   | The address to send the transaction to                   | String    |
| amount      | The amount of BCKT in `10e-18` units                     | VarLong   |
| data_length | The length of the following field                        | VarInt    |
| data        | Additional data for `BCKT Smart Contracts`, `null` if `length` is 0 | ByteArray |
