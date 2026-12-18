# Bases de dados — Restaure

Cópias públicas de bases geográficas oficiais, organizadas por estado, usadas pelo plugin QGIS **Análise de Sobreposições** como reserva quando os servidores oficiais estão fora do ar.

Os arquivos ficam nas **Releases** deste repositório, não nas pastas do código.

| Release | Conteúdo |
|---|---|
| `incra-2026-10` | `snci_XX.zip`: INCRA SNCI, imóveis certificados (cópia de 16/10/2026). `assentamentos_XX.zip`: INCRA, projetos de assentamento (via FUNAI/CMR). |

| `estaduais-2026-12` | Bases dos órgãos estaduais, um arquivo por tema e UF (`tema_XX.zip`). `embargos_estaduais_RO.zip`: SEDAM/RO, KML público baixado em 16/12/2026. `embargos_estaduais_PA.zip`: SEMAS/PA, Lista de Desmatamento Ilegal (LDI), listas manual, automatizada e sem sobreposição de 15/12/2026, sem duplicatas. |
| `federais-2026-12` | Bases de órgãos federais que não estão em servidor estável. `embargos_icmbio_XX.zip`: áreas embargadas pelo ICMBio (KML público de 18/12/2026, sem CPF/CNPJ). |

Cada `.zip` traz um GeoPackage em SIRGAS 2000 (EPSG:4674). `XX` é a sigla da UF.
