# BrazilianEngines

Versão 1.4.0 — ML-BR completo (motores, aviônicos, adaptadores, saia e
carenagem com base), variantes históricas de textura do S30 e do S20,
variante branca hipotética dos S50, base/carenagens/interstage do
VLM-1, colliders segmentados nas peças
vazadas, plumas ROWaterfall por estágio e auditoria de consistência
RO/RP-1.

Motores-foguete brasileiros para Kerbal Space Program, em dois modos:
realista em escala real com Realism Overhaul / RP-1 (o modo para o qual
foi desenhado) e stock balanceado para o Kerbol sem o RO. Série S do
IAE, motores líquidos L5/L15/L75,
família Arion, ML-BR (N04/N09/N90, aviônicos, adaptadores, saia e
carenagem), S50SL/S50Vac com base, carenagens de 4/5 m e interstage
do VLM-1, e a cápsula SARA.

## Dependências e modos de jogo

Dependência dura: **ModuleManager** (aplica os patches de cada modo).

- **Realista (RO/RP-1)**: com Realism Overhaul / RealFuels / RP-1
  instalados, o mod roda em escala real, com tech tree, TestFlight,
  EntryCost e plumas ROWaterfall (Waterfall + RealPlume/SmokeScreen).
  ROEngines fornece os modelos da família Arion e do BRA-S50 legado
  (oculto, mantido só para não quebrar saves).
- **Stock balanceado**: sem Realism Overhaul, o
  `Patches/StockBalance.cfg` ajusta empuxo, propelente, massa, Isp,
  custos e carreira para o Kerbol e adiciona pluma/som stock, sem
  tocar nos valores que o RO/RP-1 usa. Sem ROEngines, a família Arion
  fica oculta (modelo externo). Sem ModuleManager não há patch e o
  stock puro usa os valores em escala real, desproporcionais e sem
  pluma/som — instale o ModuleManager para o modo stock balanceado.

Compatibilidade opcional: RSMP (patches em `Compatibility/RSMP/`).

## Licença

MIT — ver `LICENSE`.
