# StockMap

Painel web para localizar peças num armazém por **rack e nível**, cruzar o stock com o relatório do SAP e preparar o abastecimento semanal dos técnicos.

🔗 **Demo:** [stockmap-demo.netlify.app](https://stockmap-demo.netlify.app) · PIN de edição na demo: `9999`

![StockMap](docs/screenshot.png)

> Esta é uma versão de demonstração com **dados fictícios**. A versão original é usada por uma equipa de armazém, com os dados em Firebase Firestore. Nenhum dado real da empresa está neste repositório.

## O problema

A localização das peças vivia num Excel desatualizado. Para saber o que estava em falta, era preciso cruzar à mão (PROCV) com o relatório de stock do SAP. O abastecimento semanal dos técnicos também era preparado linha a linha.

## Funcionalidades

**Mapa e busca**
- Pesquisa por código ou descrição, com a posição destacada no mapa de racks (A–J) e nas localizações especiais
- Indicadores: total cadastrado, stock positivo, mínimo, negativo e peças sem localização

**Cadastro**
- Base de peças com código, descrição, rack e nível
- Importação do relatório do SAP (`.xlsx`) com cruzamento automático:
  - quantidade **0** → stock negativo
  - quantidade **1** → stock mínimo
  - quantidade **2+** → stock positivo
  - peça do mapa ausente no relatório → tratada como 0
  - código novo no SAP → cadastrado sem localização, para localizar depois
- Edição protegida por PIN

**Aprovisionamento**
- Importa o pedido semanal de reabastecimento (Excel recebido por e-mail)
- Gera a lista de cada técnico já com o rack e o nível de cada peça
- Gera a folha de cada técnico pronta a imprimir

## Decisões técnicas

- **O SAP é a fonte de verdade da quantidade.** A app não regista entradas e saídas, para não haver movimentos duplicados entre o sistema e o SAP.
- **Ficheiro único** (`index.html`), sem build: fácil de pôr no portal interno da empresa.
- **Leitura de Excel no browser** com SheetJS, sem servidor.
- Na versão de produção, os dados ficam no **Firestore** e a equipa vê as mesmas alterações em tempo real. Nesta demo, uma pequena camada com a mesma interface do Firestore (`getDocs`, `setDoc`, `onSnapshot`) grava no `localStorage`, por isso o código da app é o mesmo e os dados podem ser repostos.

## Tecnologias

HTML · CSS · JavaScript (ES6+) · SheetJS (xlsx) · Firebase Firestore (produção) · Netlify

## Experimentar

Na barra amarela da demo podes descarregar os ficheiros de exemplo (`exemplos/`):
1. **Exemplo relatório SAP**: importa em *Cadastro* para ver o cruzamento de stock
2. **Exemplo reabastecimento**: importa em *Aprovisionamento* para gerar as listas por técnico

## Autor

**Anderson Frota** · [andersonfrota.netlify.app](https://andersonfrota.netlify.app) · [LinkedIn](https://www.linkedin.com/in/andersongfrota) · [GitHub](https://github.com/AndersonFrotaGoncalves)
