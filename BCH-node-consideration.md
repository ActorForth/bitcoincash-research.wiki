### BCHD
BCHD Is a node written in Golang the key differentiation is BCHD has no built-in wallet allowing them to support multi wallet server. Wallet server is a server that allow you to interact with wallet through wallet CLI. The Bchwallet is an experimental server wallet using grpc and not well document on the legacy JSON-rpc.
https://github.com/gcash/bchwallet#bchwallet
### ~~Bitcoin-ABC~~ (fork off BCH)
~~Bitcoin-ABC is a fork from bitcoin core written mainly in c and c++ have a builtin wallet but they try to adopt a new proposal (IFP) lead to some developer move to other BCH node instead.
https://coingeek.com/bch-developer-fee-explained-tax-or-security/~~
### BitcoinUnlimited
Bitcoin unlimited is fork from bitcoin core. that have a clear governmental policy of the project. mainly written in c , c++
Great integration with Electrum indexer
https://www.bitcoinunlimited.info/resources/BUarticles.pdf
### Bitcoin Cash Node
A relatively new bitcoin cash node
https://read.cash/@jonald_fyookball/understanding-the-differences-between-bitcoin-abc-and-bchn-d11972e4

| Node name  | Programming language used | built in wallet | connect protocol |
| ------------- | ------------- | ------------- | ------------- |
| BCHD  | Go  | no | grpc , JSON-rpc (websocket and http) |
| ~~Bitcoin-ABC~~  | c , c++  | yes | |
| Bitcoin unlimited  | c , c++ | yes | JSON-rpc http |
| Bitcoin Cash Node  | c , c++  | yes | |

See all node popularity here
https://blockchair.com/bitcoin-cash/nodes