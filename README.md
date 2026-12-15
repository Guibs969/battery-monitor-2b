# Battery Monitor — Grupo 2b (RTL)

Repositório da parte digital (RTL) do **Grupo 2b** no **Projeto 2 — Monitor/Protetor de Saúde de Bateria** da Residência em Microeletrônica CI Expert (Fase 2).

O Grupo 2b projeta um **Coulomb counter**: um bloco que acompanha a corrente da bateria ao longo do tempo e informa quanta carga entrou e saiu. A parte analógica (integrador e comparador de um modulador sigma-delta de 1ª ordem) gera um bit por ciclo de clock; a parte digital, deste repositório, conta esses bits e entrega a carga acumulada.

Escopo de referência: *Projeto 2 – Parte 2 – Escopo do Grupo 2b, versão 3*.

## Estrutura do Repositório
```text
.
├── docs/
│   └── HLD_coulomb_counter.md    # High-Level Design do bloco
├── rtl/
│   ├── cc_offset_cal.sv          # Calibração digital de offset
│   ├── cc_counter.sv             # Contador up/down de 32 bits (Q e Q_VALID)
│   └── coulomb_counter_top.sv    # Topo digital: liga calibração e contador
├── tb/
│   ├── tb_cc_counter.sv          # Teste unitário do contador
│   └── tb_coulomb_golden.sv      # Teste do topo contra o modelo de referência
├── golden/
│   └── golden_coulomb.py         # Modelo de referência em Python (gera os vetores .hex)
├── scripts/
│   ├── rtl.f                     # Lista de arquivos do RTL
│   └── run_sim.sh                # Roda o modelo e os testbenches
├── lint/
│   └── run_lint.tcl              # Checagem de regras do RTL
├── syn/
│   ├── syn.tcl                   # Síntese lógica com o SAED 90 nm
│   └── constraints.sdc           # Restrições de timing
├── dft/
│   └── dft.tcl                   # Inserção de scan e padrões de teste
└── README.md
```

## O que cada pasta vai ter
| Pasta | Conteúdo previsto | Ferramenta |
| :--- | :--- | :--- |
| `docs/` | High-Level Design (HLD): arquitetura, interface (entradas e saídas), parâmetros e decisões de projeto | — |
| `rtl/` | Módulos SystemVerilog sintetizáveis: calibração de offset, contador up/down e o topo que liga os dois | — |
| `tb/` | Testbenches: teste unitário do contador e teste do topo comparando com o modelo de referência | Synopsys VCS e Verdi |
| `golden/` | Modelo em Python do modulador e do contador, que gera os vetores de entrada e os resultados esperados | Python 3 |
| `scripts/` | Lista de arquivos do RTL e script para rodar o modelo e todos os testbenches com um comando | Synopsys VCS |
| `lint/` | Script e relatório da checagem de regras de codificação do RTL | Synopsys VC SpyGlass |
| `syn/` | Script de síntese e restrições de timing com as bibliotecas do SAED 90 nm | Synopsys Design Compiler / Fusion Compiler, PrimeTime |
| `dft/` | Script de inserção de scan e geração de padrões de teste, feito com o DFT do grupo | Synopsys TestMAX |

Nesta primeira versão, os arquivos contêm só um comentário descrevendo o que terão; o código será adicionado ao longo do projeto.

## Equipe (Grupo 2b)
| Nome | Trilha |
| :--- | :--- |
| Guilherme Ferreira Brandão | RTL |
| Laura Yamamoto de Melo | VER |
| Letícia da Silva Monteiro | DFT |
| Lívia Belo Lima | AMS |
| Rafael Cardoso | AMS |
