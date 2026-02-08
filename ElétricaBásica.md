
---

#  Fonte de Alimentação (PSU) - Resumo Completo

##  O que é uma Fonte (PSU)?

A **Fonte de Alimentação** do computador (também chamada de **PSU - Power Supply Unit**) é o componente responsável por **converter a energia da tomada** para uma energia adequada aos componentes internos do PC.

Ela transforma:

✅ **AC (CA - Corrente Alternada)** da tomada
➡️ em
✅ **DC (CC - Corrente Contínua)** usada pelo computador

---

# Entrada e Saída da Fonte

##  Entrada (Input)

A entrada da fonte vem diretamente da tomada.

| Tipo | Nome               | Significado               |
| ---- | ------------------ | ------------------------- |
| AC   | Corrente Alternada | Energia que vem da tomada |
| CA   | Corrente Alternada | Tradução de AC            |

 Faixa comum das fontes:

| Entrada  | Faixa             |
| -------- | ----------------- |
| Voltagem | **100V até 240V** |

 No Brasil, as tensões mais comuns são:

| Padrão Brasil | Voltagem |
| ------------- | -------- |
| Rede elétrica | **127V** |
| Rede elétrica | **220V** |

---

## Saída (Output)

A saída da fonte é a energia enviada para os componentes do computador.

| Tipo | Nome              | Significado         |
| ---- | ----------------- | ------------------- |
| DC   | Corrente Contínua | Energia usada no PC |
| CC   | Corrente Contínua | Tradução de DC      |

Tensões mais usadas no computador:

| Saída    | Função                            |
| -------- | --------------------------------- |
| **3.3V** | componentes eletrônicos e memória |
| **5V**   | HD/SSD e placa-mãe                |
| **12V**  | CPU, GPU e motores/coolers        |

---

#  Fonte Full Range (Real Full Range)

Uma fonte **Full Range** significa que ela aceita automaticamente diferentes tensões da rede elétrica.

📌 Exemplo:

| Tipo de Fonte  | Voltagem suportada |
| -------------- | ------------------ |
| Full Range     | **100V a 240V**    |
| Algumas fontes | **90V a 264V**     |

 Não precisa mudar chave 110V / 220V.

---

# Cores dos Fios da Fonte (Tabela)

As cores dos fios podem mudar dependendo do fabricante, mas geralmente seguem este padrão:

| Cor do fio  | Voltagem | Para que serve                         |
| ----------- | -------- | -------------------------------------- |
| 🟡 Amarelo  | **12V**  | Alimenta CPU, placa de vídeo e coolers |
| 🔴 Vermelho | **5V**   | Alimenta HD/SSD e partes da placa-mãe  |
| 🟠 Laranja  | **3.3V** | Alimenta memória RAM, SSD e circuitos  |

Observação: mesmo que os fios tenham outras cores em algumas fontes modernas, a função normalmente é a mesma.

---

#  Corrente Elétrica (A) e Voltagem (V)

## Diferença rápida:

| Unidade     | Símbolo | Significado                         |
| ----------- | ------- | ----------------------------------- |
| Voltagem    | **V**   | força da energia elétrica           |
| Corrente    | **A**   | quantidade de energia passando      |
| Resistência | **Ω**   | dificuldade de passagem da corrente |
| Potência    | **W**   | energia total consumida             |

---

# Lei de Ohm (1ª Lei)

A **Lei de Ohm** é uma das principais fórmulas da eletrônica.

📌 Fórmula principal:

[
U = R \cdot I
]

| Letra | Unidade     | Nome        |
| ----- | ----------- | ----------- |
| **U** | Volts (V)   | Tensão      |
| **R** | Ohms (Ω)    | Resistência |
| **I** | Ampères (A) | Corrente    |

---

##  Triângulo da Lei de Ohm (Macete)

```
     U
   -----
   R  I
```

Como usar:

| O que você quer descobrir | Fórmula       |
| ------------------------- | ------------- |
| Tensão (U)                | **U = R × I** |
| Corrente (I)              | **I = U ÷ R** |
| Resistência (R)           | **R = U ÷ I** |

---

# Potência Elétrica (Watts)

A potência mostra o quanto de energia está sendo usada.

 Fórmula:

[
P = U \cdot I
]

| Letra | Unidade     | Nome     |
| ----- | ----------- | -------- |
| **P** | Watts (W)   | Potência |
| **U** | Volts (V)   | Tensão   |
| **I** | Ampères (A) | Corrente |

---

# Observações Importantes

### Resistência e durabilidade

 Regra geral:

| Resistência | Corrente | Resultado                        |
| ----------- | -------- | -------------------------------- |
| Baixa       | Alta     | esquenta mais e pode durar menos |
| Alta        | Baixa    | esquenta menos e pode durar mais |

---

###  Risco de curto-circuito

Se a corrente aumentar demais (por resistência baixa ou defeito), pode ocorrer:

* superaquecimento
* queima de componentes
* curto-circuito

---

# Resumo Final (Tabela Geral)

| Item       | O que significa                           |
| ---------- | ----------------------------------------- |
| PSU        | Fonte de alimentação do PC                |
| AC / CA    | energia da tomada (corrente alternada)    |
| DC / CC    | energia usada pelo PC (corrente contínua) |
| Full Range | aceita 100V a 240V automaticamente        |
| 12V        | CPU, GPU e coolers                        |
| 5V         | HD/SSD e placa                            |
| 3.3V       | memória e circuitos                       |
| Lei de Ohm | U = R × I                                 |
| Potência   | P = U × I                                 |



### PROJETO
<img width="943" height="456" alt="image" src="https://github.com/user-attachments/assets/5f2a5f03-e2ea-43ee-a6a1-624c6bf30ad6" />



### MULTÍMETRO
O que você vai utilizar é COM (preto) e V/mA/Ω (vermelho) no multímetro

V = voltagem

A = corrente

Ω = resistencia

Antes de medir uma tomada utilizer 600 no ~V para ver a voltagem dela e se for menos de 200 (exemplo: 110) você pode usar 200 para verificar melhor a voltagem

~V = é alternada (neutro)

-...V = é continua (positivo e negativo)

->+: é onde faz um som para ver se está funcionando ou não o interruptor

OBS: geralmente nas baterias você coloca -..V (voltagem continua) no 20 e mede no lado negativo e positivo