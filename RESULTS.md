Contract ID: `0x4428E146eC6A80710368Cc1547B3A177920DDaD7`

---

Iniciando transação tx-1778194984413\
Transferência: Banco A -> Banco B | Valor: 50\
[Coordenador] Voto de Banco A: YES\
[Coordenador] Voto de Banco B: YES\
[Coordenador] Decisão final: COMMIT\
[Coordenador] Registrando decisão na Sepolia...\
[Coordenador] Decisão registrada na blockchain.\
Hash da transação: `0x20cef7e91c9b2a4cf70826470e9429396d1e87a88f718842d76aa841439b9614`

```bash
source .env && cast call $CONTRACT_ADDRESS \
  "getDecision(string)(uint8)" \
  "tx-1778194984413" \
  --rpc-url $SEPOLIA_RPC_URL
```
Result -> 1

---

Iniciando transação tx-1778195218402\
Transferência: Banco A -> Banco B | Valor: 150\
[Coordenador] Voto de Banco A: NO\
[Coordenador] Voto de Banco B: YES\
[Coordenador] Decisão final: ABORT\
[Coordenador] Registrando decisão na Sepolia...\
[Coordenador] Decisão registrada na blockchain.\
Hash da transação: `0x3e66dccac2716cc82bdcb5019cfd9dfb71f14bfb2d679b61f7cea074622175fb`

---

```bash
source .env && cast call $CONTRACT_ADDRESS \
  "getDecision(string)(uint8)" \
  "tx-1778195218402" \
  --rpc-url $SEPOLIA_RPC_URL
```
Result -> 2

---

```bash
source .env && cast call $CONTRACT_ADDRESS \
  "records(string)(string,uint8,uint256,address)" \
  "tx-1778194984413" \
  --rpc-url $SEPOLIA_RPC_URL
```

Result
```bash
"tx-1778194984413"
1
1778194992 [1.778e9]
0xd83B7036B0b16a6F74600f19C9C6C9B236DdaF78
```

---

```bash
source .env && cast call $CONTRACT_ADDRESS \
  "records(string)(string,uint8,uint256,address)" \
  "tx-1778195218402" \
  --rpc-url $SEPOLIA_RPC_URL
```

Result
```bash
"tx-1778195218402"
2
1778195220 [1.778e9]
0xd83B7036B0b16a6F74600f19C9C6C9B236DdaF78
```
