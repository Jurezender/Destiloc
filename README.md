# Destiloc - Rastreabilidade de Bebidas Destiladas

Trabalho de Conclusão de Curso · Bacharelado em Sistemas de Informação
Instituto Federal do Espírito Santo, Campus Cachoeiro de Itapemirim

Autoria: Julia Rezende Rodrigues

Orientação: Prof. Dr. João Paulo de Brito Gonçalves

---

## Sumário

- [O que é](#o-que-é)
- [O que a blockchain resolve e o que ela não resolve](#o-que-a-blockchain-resolve-e-o-que-ela-não-resolve)
- [Como o sistema funciona](#como-o-sistema-funciona)
- [Consulta pública e detecção de leituras suspeitas](#consulta-pública-e-detecção-de-leituras-suspeitas)
- [Arquitetura](#arquitetura)
- [Contratos inteligentes](#contratos-inteligentes)
- [Onde cada dado fica](#onde-cada-dado-fica)
- [Principais tecnologias](#principais-tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Testes](#testes)
- [Redes de teste e endereços dos contratos](#redes-de-teste-e-endereços-dos-contratos)
- [Medição de custos entre as redes](#medição-de-custos-entre-as-redes)
- [Limitações](#limitações)

---

## O que é

O Destiloc é um protótipo de rastreabilidade para a cadeia produtiva de bebidas alcoólicas destiladas (cachaça, uísque, vodca e gin) que usa blockchain e contratos inteligentes.

Ele registra os insumos, os lotes de produção, as etapas de cada lote e o envasamento. Cada garrafa envasada recebe um token ERC-721 único, ligado ao lote de origem, e um QR Code. O consumidor lê o QR Code e consulta todo o histórico da garrafa, sem precisar de conta nem de carteira digital.

O escopo vai do fornecedor de insumos até o envasamento, mais a consulta do consumidor. As etapas de distribuição e varejo não são modeladas no protótipo.

---

## O que a blockchain resolve e o que ela não resolve

A blockchain é usada para:

- guardar o histórico sem permitir alteração retroativa;
- registrar qual carteira fez cada operação;
- aplicar as mesmas regras a todos os participantes, porque elas estão no código dos contratos;
- permitir que qualquer pessoa consulte e audite os registros.

Ela **não**:

- verifica o produto físico nem a composição da bebida;
- garante que a informação registrada por um participante seja verdadeira (ela guarda um dado errado do mesmo jeito que um dado certo);
- impede que alguém copie o QR Code de uma garrafa;
- substitui análises laboratoriais, perícia ou fiscalização.

---

## Como o sistema funciona

### Participantes e papéis

| Papel | O que faz |
|---|---|
| Administrador | Aprova o acesso dos participantes e concede os papéis |
| Fornecedor | Registra os lotes de insumos e indica o produtor destinatário |
| Produtor | Avalia os insumos recebidos, cria os lotes de produção, registra as etapas e designa o envasador |
| Envasador | Registra o envasamento e emite as garrafas |
| Consumidor | Consulta o histórico da garrafa pelo QR Code, sem login |

O acesso tem dois níveis. Primeiro o participante cria uma conta na aplicação e vincula a sua carteira MetaMask, assinando um desafio. Depois o administrador aprova a carteira e registra o papel no contrato. Enquanto a carteira não é aprovada, nenhuma funcionalidade operacional fica disponível. Uma mesma carteira pode ter mais de um papel.

### Fluxo de rastreamento

1. **Registro do insumo** (fornecedor). Informa a classificação, a quantidade, a origem, os documentos e o produtor destinatário.
2. **Avaliação do insumo** (produtor destinatário). Aprova ou reprova o lote de insumo. Só insumos aprovados podem ser usados na produção.
3. **Registro do lote de produção** (produtor). Escolhe o tipo de bebida e vincula os insumos aprovados.
4. **Execução das etapas** (produtor). Registra cada etapa, com data de início e de fim, insumos usados e documentos. O contrato só aceita as etapas na ordem definida para cada tipo de bebida.
5. **Conclusão e designação** (produtor). Conclui a produção e designa o envasador responsável.
6. **Registro do envasamento** (envasador designado). Só pode ser feito em um lote concluído.
7. **Emissão das garrafas** (envasador). Cada garrafa vira um token ERC-721 não transferível, com um QR Code próprio.
8. **Consulta pública** (consumidor). Pelo QR Code, qualquer pessoa vê a origem e a jornada de produção da garrafa.

Até a conclusão (passos 3 a 5), o produtor responsável pode **cancelar o lote**, informando uma justificativa. Um lote cancelado não aceita novos insumos nem etapas e não gera garrafas, mas o que já foi registrado continua consultável.

As regras de negócio completas estão em [`Regras_Negocio.md`](Regras_Negocio.md).

---

## Consulta pública e detecção de leituras suspeitas

Ao abrir a consulta, o sistema pede autorização para registrar a **localização aproximada** da leitura e explica para que ela serve. As coordenadas são arredondadas para duas casas decimais (cerca de 1 km), então o endereço exato nunca é guardado. Se a pessoa não autorizar, nada é registrado e o histórico não é exibido. Essa é uma escolha do protótipo, porque é a localização que permite perceber quando o mesmo QR Code está sendo lido em lugares diferentes.

A cada nova leitura, o backend compara a posição com a leitura anterior da mesma garrafa:

1. Calcula a distância entre os dois pontos pela **fórmula de Haversine** (Equação 5.1 do TCC), que mede o menor caminho entre dois pontos sobre a superfície da Terra a partir da latitude e da longitude.

   ```
   d = 2R · arcsin( √( sin²((φ₂ − φ₁)/2) + cos φ₁ · cos φ₂ · sin²((λ₂ − λ₁)/2) ) )
   ```

   φ₁ e φ₂ são as latitudes, λ₁ e λ₂ são as longitudes (em radianos) e R é o raio médio da Terra (6.371 km). No código, a fórmula está escrita na forma equivalente com `atan2`, que dá o mesmo resultado e é mais estável numericamente (veja `backend/src/servicos/scans.ts`).

2. Divide essa distância pelo tempo entre as duas leituras, o que dá a **velocidade implícita**.
3. Se a velocidade passar de **500 km/h**, a leitura nova é marcada como suspeita, e o motivo (distância, intervalo e velocidade) aparece em destaque no histórico da garrafa.

A primeira leitura de uma garrafa nunca é suspeita, porque não há com o que comparar, e leituras com menos de um segundo de diferença não passam pela verificação, para evitar alertas falsos causados por pequenas variações do GPS. Uma leitura suspeita **não prova** a falsificação. Ela só indica que o código provavelmente foi copiado e merece verificação.

A cidade, o estado e o país de cada leitura são obtidos pelo serviço Nominatim, do OpenStreetMap. As leituras aparecem em uma lista e em um mapa (Leaflet).

Na mesma tela, o consumidor pode **denunciar** uma garrafa suspeita, informando o que observou, onde e quando consumiu, sem se identificar. A denúncia vai para o administrador analisar e, enquanto isso, quem consultar qualquer garrafa do mesmo lote vê um aviso de que o lote está em investigação.

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│  Interface web (React + MetaMask + ethers.js)                   │
│  Telas dos participantes e consulta pública                     │
└───────┬─────────────────────────────────────────────┬───────────┘
        │ HTTP                                        │ transações
        │                                             │ assinadas
┌───────▼──────────────────────────────┐              │ na MetaMask
│  Backend (Fastify + ethers.js)       │              │
│  Autenticação, leitura dos contratos,│              │
│  consultas públicas, envio ao IPFS   │              │
└───┬──────────────┬──────────────┬────┘              │
    │              │              │ leitura           │
┌───▼────────┐ ┌───▼─────────┐ ┌──▼─────────────────────▼──────────┐
│ PostgreSQL │ │ IPFS        │ │ Blockchain (Sepolia)               │
│ (Neon)     │ │ (Pinata)    │ │ Quatro contratos inteligentes      │
└────────────┘ └─────────────┘ └────────────────────────────────────┘
```

- **Interface web.** As operações de escrita (registrar insumo, etapa, envasamento etc.) são assinadas pelo próprio participante na MetaMask e enviadas direto aos contratos pela biblioteca ethers.js, executada no navegador. O backend nunca assina transações em nome do usuário.
- **Backend.** Cuida da autenticação (conta + assinatura da carteira), lê os contratos, registra as consultas públicas e as denúncias e envia os documentos ao IPFS. É o único ponto que conhece as credenciais do Pinata.
- **Banco de dados (PostgreSQL).** Guarda os dados auxiliares, como o cadastro dos usuários, o vínculo entre carteira e conta, as consultas públicas e as denúncias.
- **IPFS (Pinata).** Guarda os documentos anexados e os arquivos de metadados em JSON.
- **Blockchain.** Executa os contratos e guarda os registros essenciais de insumos, produção, envasamento e garrafas.

---

## Contratos inteligentes

| Contrato | Responsabilidade |
|---|---|
| `ContratoAcesso` | Papéis e permissões (administrador, fornecedor, produtor e envasador) |
| `ContratoInsumos` | Lotes de insumos, avaliação pelo produtor destinatário, correções documentais e invalidação |
| `ContratoProducao` | Lotes de produção, vínculo de insumos aprovados, etapas em ordem por tipo de bebida, conclusão, designação do envasador e cancelamento |
| `ContratoEnvasamento` | Envasamentos e emissão das garrafas como tokens ERC-721 não transferíveis (uma garrafa = um token) |

Os contratos se relacionam em cadeia. O `ContratoEnvasamento` consulta o `ContratoProducao`, que consulta o `ContratoInsumos`, e os três consultam o `ContratoAcesso` para verificar os papéis. Quando uma regra é violada, o contrato reverte a operação com um erro específico, e a interface mostra uma mensagem clara ao usuário.

Os contratos foram compilados com Solidity 0.8.24, otimizador habilitado (200 execuções), compilação via IR e EVM Cancun, e usam a biblioteca OpenZeppelin 5.6.1.

---

## Onde cada dado fica

| Dado | Onde fica | Por quê |
|---|---|---|
| Insumos, lotes, etapas, envasamentos, garrafas e a carteira de cada operação | Blockchain | São os dados essenciais à rastreabilidade e não podem ser alterados |
| Documentos anexados (PDF, JPG, PNG) e metadados em JSON | IPFS | São volumosos. A blockchain guarda só a referência (`metadataURI`) |
| Nome, e-mail, empresa, CNPJ e vínculo carteira-conta | PostgreSQL | São dados pessoais e precisam poder ser corrigidos ou apagados |
| Consultas públicas (localização aproximada e data) e denúncias | PostgreSQL | Dados auxiliares, também sujeitos à LGPD |

### Como os documentos vão para o IPFS

1. O usuário seleciona os arquivos na interface.
2. O frontend envia cada arquivo ao backend.
3. O backend envia o arquivo ao Pinata/IPFS, que devolve um CID individual para cada um.
4. A aplicação gera um JSON de metadados com os dados do registro e os CIDs dos arquivos.
5. Esse JSON também vai para o IPFS, e o `metadataURI` resultante (`ipfs://...`) é gravado no contrato.

O JWT do Pinata fica somente no `backend/.env` e nunca é exposto no frontend.

### Dados pessoais (LGPD)

Nenhum dado cadastral vai para a blockchain. Na cadeia, o participante aparece apenas como um endereço de carteira, que é um pseudônimo. Documentos enviados ao IPFS ficam públicos e não podem ser apagados com garantia, por isso a orientação é não anexar dados pessoais. A conformidade com a LGPD não foi avaliada por análise jurídica.

---

## Principais tecnologias

| Camada | Tecnologias |
|---|---|
| Contratos | Solidity 0.8.24 · OpenZeppelin 5.6.1 · Hardhat 2.28.6 |
| Backend | Node.js · Fastify · TypeScript · ethers.js · PostgreSQL (Neon) · Vitest |
| Frontend | React · TypeScript · Vite · MetaMask · ethers.js · Leaflet · Vitest |
| Armazenamento | IPFS (Pinata) |
| Redes | Sepolia (sistema completo) e Arbitrum Sepolia, Base Sepolia, Linea Sepolia, Monad Testnet e MegaETH Testnet (só os contratos, para comparação de custos) |

---

## Estrutura do projeto

```
destiloc/
├── Regras_Negocio.md       # Regras de negócio detalhadas do protótipo
│
├── contratos/              # Contratos Solidity, testes e scripts
│   ├── contracts/          # Código-fonte dos contratos (.sol) e interfaces
│   ├── test/               # Suíte de testes do Hardhat (145 testes)
│   ├── scripts/
│   │   ├── deploy.js                 # Implanta os quatro contratos em uma rede
│   │   ├── exportar-frontend.js      # Exporta ABIs e endereços para o frontend
│   │   ├── medir-custos.js           # Mede gas, taxa e tempo de cada operação
│   │   └── preparar-compilador.js    # Compilador local, para redes que bloqueiam o download
│   ├── implantacao-<rede>.json       # Endereços, transações e gas da implantação em cada rede
│   └── medicoes/                     # Resultados brutos das medições de custo
│
├── backend/                # API Fastify (Node.js + TypeScript)
│   ├── src/
│   │   ├── rotas/          # Endpoints HTTP (auth, carteiras, admin, garrafa, scans, denúncia, IPFS)
│   │   ├── servicos/       # Autenticação, desafios de assinatura, consultas, Haversine, Pinata
│   │   ├── blockchain/     # ABIs, endereços e cliente ethers para leitura dos contratos
│   │   ├── middlewares/    # Verificação de JWT e de papel
│   │   └── db/             # Schema SQL, migrations e acesso ao PostgreSQL
│   └── test/               # Testes adicionais (os demais ficam ao lado do código, em *.test.ts)
│
└── frontend/               # Interface web (React + TypeScript)
    └── src/
        ├── paginas/        # Telas da aplicação
        ├── componentes/    # Componentes reutilizáveis
        ├── contexto/       # Contextos React (carteira, papéis, autenticação)
        ├── lib/            # Utilitários, formatadores, tipos e validações
        ├── contracts/      # ABIs e endereços dos contratos por rede
        └── ipfs/           # Envio de arquivos e JSON ao IPFS via backend
```

---

## Como executar

### Pré-requisitos

- Node.js 20 ou superior (os resultados do TCC foram obtidos com o Node.js v24.16.0)
- MetaMask instalada no navegador
- Conta gratuita no [Pinata](https://app.pinata.cloud) para obter um JWT
- PostgreSQL local **ou** uma string de conexão do [Neon](https://neon.tech)

### 1. Contratos

```bash
cd contratos
npm ci
npm run compile
```

> Se a sua rede bloquear o download do compilador Solidity (`binaries.soliditylang.org`), rode antes `npm run compilador:local`. Ele copia o compilador do pacote npm `solc`, na mesma versão do projeto, para o cache do Hardhat.

Para rodar localmente com um nó do Hardhat:

```bash
# Terminal 1 — sobe a blockchain local
npm run node:local

# Terminal 2 — implanta os contratos e exporta as ABIs para o frontend
npm run deploy:local
```

### 2. Backend

```bash
cd backend
npm ci
cp .env.example .env
```

Preencha pelo menos estas variáveis no `.env` (o arquivo de exemplo explica cada uma):

```env
DATABASE_URL=postgresql://usuario:senha@localhost:5432/destiloc
PINATA_JWT=seu_jwt_do_pinata
JWT_SECRET=uma-string-secreta-com-pelo-menos-32-caracteres
ADMIN_WALLET=0xSuaCarteiraAdmin
RPC_URL_SEPOLIA=https://eth-sepolia.g.alchemy.com/v2/SUA_KEY
```

Crie as tabelas e inicie o servidor:

```bash
npm run db:schema
npm run dev
```

O servidor sobe na porta `3001`. Para conferir, `GET http://localhost:3001/health` deve responder `{"status":"ok"}`.

### 3. Frontend

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

O `.env` de exemplo já aponta para o nó local e para o backend em `localhost:3001`. Acesse `http://localhost:5173` com a MetaMask instalada.

---

## Testes

| Parte | Comando | Testes | O que cobrem |
|---|---|---|---|
| Contratos | `cd contratos && npm test` | 145 | Os quatro contratos e o fluxo completo, da produção à consulta |
| Backend | `cd backend && npm test` | 122 | Autenticação, vínculo de carteira, consultas, detecção de leituras suspeitas, IPFS (com o Pinata simulado) |
| Frontend | `cd frontend && npm test` | 68 | Validação da sequência das etapas de cada bebida e dos arquivos enviados ao IPFS |

Nos contratos, cada regra é testada nos dois sentidos. O caso válido precisa ser aceito e o caso inválido precisa ser rejeitado, inclusive quando a operação é tentada por uma conta sem o papel exigido. Entre os cenários estão o controle de acesso, a ordem das etapas de cada bebida, a exigência de insumos aprovados, a designação do envasador, o cancelamento de lotes e o bloqueio de transferência das garrafas. Os testes rodam em uma blockchain local, em memória, criada pelo próprio Hardhat a cada execução.

Os testes do backend e do frontend simulam o banco de dados e a blockchain. O funcionamento integrado de todos os componentes foi verificado manualmente, na Sepolia.

---

## Redes de teste e endereços dos contratos

O sistema completo (interface, backend e contratos) funciona na **Sepolia**. Nas outras cinco redes foram implantados só os contratos, com o mesmo código e o mesmo script, sem nenhum ajuste, para comparar os custos.

| Rede | Chain ID | Tipo |
|---|---|---|
| Sepolia | 11155111 | Camada 1 (rede de teste da Ethereum) |
| Arbitrum Sepolia | 421614 | Camada 2, rollup otimista |
| Base Sepolia | 84532 | Camada 2, rollup otimista (OP Stack) |
| Linea Sepolia | 59141 | Camada 2, ZK-rollup |
| Monad Testnet | 10143 | Camada 1 independente (a taxa é paga em MON, e não em ETH) |
| MegaETH Testnet | 6343 | Camada 2 otimista de alto desempenho, com dados no EigenDA |

| Contrato | Sepolia | Demais redes (mesmo endereço nas cinco) |
|---|---|---|
| `ContratoAcesso` | `0x3772ab17e7BE29bAf08d8F47182a372E5baFe61c` | `0xda81ba0bc8B5df00B4b7685F6B2E988D33f9038E` |
| `ContratoInsumos` | `0x3B136830501DaFe555613651FdcB49c4E7c138aD` | `0xEc16392cc714c1B04620a4822675a690Ec6e0A46` |
| `ContratoProducao` | `0xFEFe5Eb6Bf1CE60B4AD8D379fEF33cD264Cbd5A3` | `0x545B89F81698b40Cd90B84A523A86671EB274522` |
| `ContratoEnvasamento` | `0x97748E2242bb3557Ada497CecE073c34B1404586` | `0x00fEf30384Cd94c428249732996090Ec25D8856E` |

Os endereços são iguais nas cinco redes porque dependem da carteira que implanta e do número de transações que ela já enviou, e a carteira estava no mesmo ponto em todas. Os detalhes de cada implantação (hash da transação, bloco e gas) estão nos arquivos `contratos/implantacao-<rede>.json`.

### Implantar em uma rede

Copie `contratos/.env.example` para `contratos/.env` e preencha a chave privada de uma **carteira de teste** e a URL RPC da rede desejada:

```env
PRIVATE_KEY=0xSuaChavePrivadaDeTeste
SEPOLIA_RPC_URL=https://...
ARBITRUM_SEPOLIA_RPC_URL=https://...
BASE_SEPOLIA_RPC_URL=https://...
LINEA_SEPOLIA_RPC_URL=https://...
MONAD_TESTNET_RPC_URL=https://...
MEGAETH_TESTNET_RPC_URL=https://...
```

Depois rode o deploy para a rede escolhida (os nomes das redes estão em `hardhat.config.js`):

```bash
cd contratos
npm run deploy:sepolia
# ou, para as outras redes
npx hardhat run scripts/deploy.js --network arbitrumSepolia
```

A carteira precisa de moeda de teste da rede, que pode ser obtida de graça nas faucets de cada uma.

> **Nunca versione o `.env` com uma chave privada real.** Use sempre uma carteira de teste, sem fundos reais. O `.env` já está no `.gitignore`.

---

## Medição de custos entre as redes

O script `contratos/scripts/medir-custos.js` executa as dez operações do fluxo do sistema em uma rede, repetindo cada uma várias vezes, e registra o gas consumido, o limite de gas, o preço do gas, a taxa debitada e o tempo de confirmação de cada transação.

```bash
cd contratos
npx hardhat run scripts/medir-custos.js --network baseSepolia
```

Variáveis opcionais: `REPETICOES` (padrão 5), `GARRAFAS` emitidas por chamada (padrão 3) e `GAS_LIMIT_FIXO` (em branco, a própria rede estima o limite). O script usa os contratos já implantados, lidos de `implantacao-<rede>.json`, nunca imprime a chave privada e se recusa a rodar em redes principais. Os resultados são salvos em `contratos/medicoes/`.

Resumo dos resultados (detalhados no Capítulo 5 do TCC):

- Os contratos funcionaram nas seis redes sem nenhuma alteração.
- Arbitrum, Base e Linea Sepolia consumiram praticamente o mesmo gas. A Sepolia consumiu de 3,2 a 4,3 vezes mais, provavelmente por causa da atualização Glamsterdam, já ativa nela.
- Nas redes de camada 2, a taxa média por operação foi de 31 a 190 vezes menor que na Sepolia. A MegaETH teve a menor taxa, mas guarda os dados fora da Ethereum.
- Na rede principal da Ethereum, o fluxo mínimo de um lote custaria cerca de US$ 3,55 sem a Glamsterdam e US$ 14,49 com ela (preço do gas e cotação do ETH de 16/10/2026).

---

## Limitações

- O sistema completo funciona apenas na Sepolia. Nas outras redes só os contratos foram implantados.
- Os testes do backend e do frontend simulam o banco e a blockchain, e não há testes automatizados de ponta a ponta nem testes de carga.
- As medições de custo foram feitas em redes de teste, com poucas repetições e com o preço do gas e a cotação do ETH de um único dia.
- A veracidade dos dados registrados continua dependendo de cada participante, e o QR Code pode ser copiado. A detecção de leituras suspeitas ajuda a perceber cópias, mas não as impede.
- O protótipo não foi avaliado com usuários reais da cadeia produtiva.

Como trabalhos futuros, o TCC sugere colocar o sistema completo em uma rede de camada 2, criar testes de ponta a ponta e de carga, integrar sensores IoT aos equipamentos de produção e usar etiquetas NFC e lacres invioláveis nas garrafas.
