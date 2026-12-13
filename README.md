# Otimização de Rotas no Espaço Aéreo Brasileiro

Aplicação em Java que encontra a **melhor rota entre dois aeroportos** usando dados reais de voos. A malha aérea é modelada como um **grafo**, e a busca usa uma versão do algoritmo de **Dijkstra** que leva em conta horários e tempo de conexão.

> Trabalho em grupo da disciplina **Algoritmos e Estruturas de Dados II**, Engenharia de Software, PUCRS.

## O problema

Com quase 90 mil voos previstos em março de 2026 e mais de 10 mil aeródromos, qual sequência de voos leva um passageiro da origem ao destino **chegando o mais cedo possível**, respeitando o tempo mínimo para trocar de avião?

Além disso: quais aeroportos são os principais **hubs** do país, e o que acontece com as rotas se um deles parar?

## Como o problema foi modelado

- **Vértices:** aeroportos.
- **Arestas:** voos, cada um com horário de partida e de chegada.
- **Custo:** o horário de chegada. Em vez de somar distâncias, a busca escolhe sempre o caminho que chega mais cedo.
- **Regras de conexão:** nenhuma espera na origem, 60 minutos em hubs e 45 minutos nos demais aeroportos. Um voo só entra na rota se partir depois desse tempo mínimo.
- **Hubs:** os 5 aeroportos nacionais com maior grau (soma de voos que entram e saem).
- **Cenário de falha:** o usuário pode remover um dos hubs do grafo antes da busca, para ver como a rota muda.

## Funcionalidades

- Leitura de aeroportos, companhias, aeronaves e voos a partir de arquivos CSV.
- Busca da rota que chega mais cedo, com o tempo de espera em cada conexão.
- Ranking dos 5 principais hubs nacionais.
- Opção de remover um hub antes de buscar a rota.
- Resumo da viagem (tempo em voo, tempo total com esperas, número de conexões) e um link do Google Maps com o trajeto.

## Dados

| Arquivo | Conteúdo | Registros |
|---|---|---|
| `dados/voos_mar2026.csv` | Voos previstos em março de 2026 | ~89,5 mil |
| `dados/aerodromos.csv` | Aeroportos e aeródromos | ~10,5 mil |
| `dados/cias.csv` | Companhias aéreas | 69 |
| `dados/aeronaves.csv` | Modelos de aeronave | 93 |

## Tecnologias

- Java puro, sem frameworks
- Estruturas de dados: grafo com lista de adjacência (`HashMap`), fila de prioridade (`PriorityQueue`)
- `java.time` para horários e durações

## Como executar

Pré-requisito: JDK 11 ou superior.

```bash
# a partir da raiz do projeto (onde ficam src/ e dados/)
javac -d bin src/*.java
java -cp bin Main
```

Rode a partir da raiz, porque os arquivos em `dados/` são lidos por caminho relativo.

## Exemplo de execução

Porto Alegre (SBPA) para Recife (SBRF), saindo a partir de 15/03/2026 às 06:00, sem remover hub:

```text
Trecho 1:
SBPA - SALGADO FILHO -> SBGR - GUARULHOS - GOVERNADOR ANDRÉ FRANCO MONTORO
Partida : 15/03/2026 07:40
Chegada : 15/03/2026 09:25

Trecho 2:
SBGR - GUARULHOS - GOVERNADOR ANDRÉ FRANCO MONTORO -> SBRF - GUARARAPES - GILBERTO FREYRE
Partida : 15/03/2026 10:35
Chegada : 15/03/2026 13:40
Espera na conexão: 1h 10min

Tempo total de voo (só em ar): 4h 50min
Tempo total de viagem (com esperas): 7h 40min
Voos: 2 | Conexões: 1
```

O programa pede origem, destino, data e hora de partida e se deve remover um hub.

## Estrutura do projeto

```text
.
├── src/
│   ├── GrafoAereo.java       # grafo, hubs, remoção de aeroporto e busca da rota
│   ├── LeitorCSV.java        # leitura dos dados
│   ├── ImpressoraRotas.java  # exibição da rota e das esperas nas conexões
│   └── ...                   # classes de domínio (Voo, Aeroporto, Aeronave, CompanhiaAerea)
├── dados/                    # arquivos CSV
└── README.md
```

## Equipe e minha contribuição

Trabalho em grupo com Kauã de Lima Martins e Matheus Borges de Toledo Guerra.

**Minha parte:** a busca da melhor rota (Dijkstra com horários e regras de conexão) na classe `GrafoAereo`.
