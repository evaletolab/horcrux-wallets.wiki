Welcome to the horcrux-wallets wiki!


# Xrefs

* [dif between pbkdf2 and sha256](https://crypto.stackexchange.com/questions/35275/whats-the-difference-between-pbkdf-and-sha-and-why-use-them-together)
* [La publication de sécurité de Dswiss et SecureSafe](https://www.dswiss.com/userdata/downloads/mpm-securesafe-security-paper.pdf)
* [La boîte à outils](https://github.com/ethers-io/ethers.js) ([la version interactive](https://playground.ethers.org/))
  * ne pas utiliser Axios mais ethers.utils.fetchJson
  * [utiliser pbkdf2 à la place SHA256 pour la dérivation de clé](https://github.com/ethers-io/ethers.js/blob/ce8f1e4015c0f27bf178238770b1325136e3351a/packages/pbkdf2/README.md) 
  * `const { pbkdf2 } = require("@ethersproject/pbkdf2");`

