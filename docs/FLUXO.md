# Fluxos de água e energia

## Percurso proposto da água

1. **Chuva:** água coletada pela superfície de captação.
2. **Retenção inicial:** tela ou grade remove folhas e resíduos maiores.
3. **Descarte inicial:** a primeira água da chuva é desviada para reduzir sujeira acumulada na superfície de coleta.
4. **Pré-filtragem:** partículas suspensas maiores são retidas.
5. **Filtragem principal:** a água atravessa os meios filtrantes selecionados e validados.
6. **Desinfecção:** a água passa por uma câmara UV dimensionada para a vazão real.
7. **Armazenamento:** a água segue para reservatório fechado e protegido.
8. **Distribuição:** retirada por torneira ou ponto de acesso protegido.

O arranjo exato e a ordem de componentes deverão ser confirmados por projeto técnico. A turbina, se utilizada, deve ser posicionada apenas após estudo hidráulico para não comprometer o tratamento nem reduzir excessivamente a vazão.

## Integração energética

A proposta considera três possibilidades:

- Painéis solares como fonte principal.
- Microturbina no fluxo de água para recuperar uma parte da energia hidráulica disponível.
- Mecanismos cinéticos comunitários como fonte complementar, caso os testes indiquem viabilidade.

A energia pode ser armazenada em bateria apropriada e gerenciada para alimentar os componentes essenciais, especialmente a desinfecção UV e os controles.

## Observação importante sobre o ciclo

Não se deve criar um retorno contínuo de água apenas para tentar gerar energia repetidamente. Bombear água de volta para uma posição mais alta consome energia; isso não cria energia líquida. Qualquer circuito de recirculação deve ter uma finalidade hidráulica ou de teste claramente definida e um balanço energético demonstrável.

## Diagrama textual

```text
CHUVA
  ↓
CAPTAÇÃO
  ↓
TELA + DESCARTE DA PRIMEIRA ÁGUA
  ↓
PRÉ-FILTRAGEM
  ↓
FILTRAGEM PRINCIPAL
  ↓
DESINFECÇÃO UV
  ↓
RESERVATÓRIO PROTEGIDO
  ↓
PONTO DE DISTRIBUIÇÃO

ENERGIA:
PAINÉIS SOLARES ─┐
MICROTURBINA ────┼─> CONTROLE / ARMAZENAMENTO ─> UV E COMPONENTES
CINÉTICA (OPC.) ─┘
```
