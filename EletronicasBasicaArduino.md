
## 🔥 O que é Arduino?

O **Arduino** é uma plataforma de prototipagem eletrônica **open source** (código aberto), criada para facilitar o aprendizado e a criação de projetos envolvendo **eletrônica e programação**.

Ele é muito usado por iniciantes e profissionais para desenvolver sistemas que interagem com o ambiente usando sensores e atuadores.

Com Arduino é possível criar projetos como:

* Pisca LED
* Semáforo
* Robôs
* Alarmes
* Automação residencial
* Controle de motores
* Sistemas inteligentes

---

## 🧠 Como o Arduino funciona?

O Arduino funciona através de uma placa eletrônica que possui um **microcontrolador**, que é como se fosse o “cérebro” do projeto.

📌 Exemplo de microcontrolador comum: **ATmega328** (Arduino UNO).

Esse microcontrolador executa comandos que você programa e controla os componentes conectados na placa.

A programação é feita pelo computador via **USB**, usando a **Arduino IDE**, com linguagem baseada em **C/C++**.

---

## 🌍 Principais áreas de uso do Arduino

O Arduino pode ser utilizado em várias áreas importantes:

✅ **Automação** (portões, luzes automáticas, sensores)
✅ **Robótica** (carros robôs, braços robóticos)
✅ **IoT (Internet das Coisas)** (dispositivos conectados à internet)
✅ **Sistemas embarcados** (equipamentos inteligentes)
✅ **Educação** (ensino de programação e eletrônica)

---

# 📝 Comentários no Arduino

Os **comentários** servem para explicar o código, porém **não são executados** pelo Arduino.

Eles ajudam muito na organização e também facilitam o entendimento para outras pessoas que vão ler o projeto.

---

## 📌 Tipos de comentários no Arduino

### ✅ 1. Comentário de Cabeçalho (Documentação)

Usado para descrever o projeto no início do código:

```cpp
/**
 * Projeto: Pisca LED
 * Autor: Seu nome
 * Descrição: Código que faz o LED piscar.
 */
```

---

### ✅ 2. Comentário em Bloco

Usado para várias linhas:

```cpp
/*
  Comentário em bloco.
  Pode ter várias linhas.
  Muito usado para explicações grandes.
*/
```

---

### ✅ 3. Comentário em Linha

Usado para explicar uma linha específica:

```cpp
// Comentário em linha
```

---

## ⭐ Boas práticas com comentários

✔ Explique o **porquê** do código e não só o que ele faz
✔ Seja direto e objetivo
✔ Sempre mantenha os comentários atualizados
✔ Use comentários para facilitar o entendimento no futuro

🚫 Evite comentários óbvios demais como:

```cpp
x = 1; // x é igual a 1
```

---

# 💡 Projeto Inicial: Piscar LED (Blink)

📌 Esse é o projeto mais usado para iniciantes porque ensina como controlar uma saída digital.

### 🎯 Objetivo

Acender e apagar um LED conectado ao pino digital **13**.

---

# ⚙️ Principais comandos usados no Arduino

## 🔧 `pinMode()`

Exemplo:

```cpp
pinMode(13, OUTPUT);
```

📌 Função: define se o pino será:

* `INPUT` (entrada)
* `OUTPUT` (saída)

➡️ No caso acima, o pino 13 será saída, ou seja, o Arduino pode mandar energia para ele.

---

## 🔧 `digitalWrite()`

Exemplo:

```cpp
digitalWrite(13, HIGH);
```

📌 Função: envia um valor lógico para o pino.

* `HIGH` = ligado (5V)
* `LOW` = desligado (0V)

⚠️ Sempre escreva `HIGH` e `LOW` com letras maiúsculas.

---

## ⏳ `delay()`

Exemplo:

```cpp
delay(1000);
```

📌 Função: pausa o código por um tempo.

* 1000 ms = 1 segundo
* 500 ms = meio segundo
* 100 ms = 0,1 segundo

➡️ Quanto menor o delay, mais rápido o LED pisca.

---

# 🧩 Funções principais do Arduino

## `setup()`

📌 Executa **uma única vez** quando o Arduino liga.

Geralmente usada para:

* configurar pinos
* iniciar comunicação serial
* preparar sensores

---

## `loop()`

📌 Executa **para sempre**, repetidamente.

Tudo dentro do `loop()` será repetido enquanto o Arduino estiver ligado.

---

# ✅ Código Completo: LED Piscando

```cpp
/**
 * Projeto: Pisca LED (Blink)
 * Descrição: Faz o LED do pino 13 piscar continuamente.
 */

void setup() {
  pinMode(13, OUTPUT); // configura o pino 13 como saída
}

void loop() {
  digitalWrite(13, HIGH); // liga o LED
  delay(1000);            // espera 1 segundo

  digitalWrite(13, LOW);  // desliga o LED
  delay(1000);            // espera 1 segundo
}
```

---

# 🔌 Esquema do Circuito (LED no pino 13)

📌 Exemplo básico de ligação:

```
[Arduino UNO]
   |
   |--- Pino 13 ---|>--- LED --- Resistor 220Ω --- GND
```

⚠️ O resistor (220Ω) é importante para evitar que o LED queime.

---

# 📌 Resumo rápido dos comandos

| Comando          | Para que serve                      |
| ---------------- | ----------------------------------- |
| `pinMode()`      | define se o pino é entrada ou saída |
| `digitalWrite()` | liga ou desliga um pino             |
| `delay()`        | espera um tempo                     |
| `setup()`        | roda apenas 1 vez                   |
| `loop()`         | roda infinitamente                  |

---

# 🚦 DESAFIO: SEMÁFORO COM ARDUINO

## 🎯 Objetivo

Criar um semáforo com 3 LEDs:

🔴 Vermelho
🟡 Amarelo
🟢 Verde

---

## 🧠 Como funciona o semáforo?

* Verde ligado por alguns segundos
* Amarelo ligado por alguns segundos
* Vermelho ligado por alguns segundos
* Depois repete tudo novamente

---

## 🔥 Código completo do Semáforo

📌 Exemplo usando:

* Verde no pino 8
* Amarelo no pino 9
* Vermelho no pino 10

```cpp
/**
 * Projeto: Semáforo com Arduino
 * Autor: Seu nome
 * Descrição: Simula um semáforo com 3 LEDs.
 */

int verde = 8;
int amarelo = 9;
int vermelho = 10;

void setup() {
  pinMode(verde, OUTPUT);
  pinMode(amarelo, OUTPUT);
  pinMode(vermelho, OUTPUT);
}

void loop() {
  // Verde ligado
  digitalWrite(verde, HIGH);
  digitalWrite(amarelo, LOW);
  digitalWrite(vermelho, LOW);
  delay(3000);

  // Amarelo ligado
  digitalWrite(verde, LOW);
  digitalWrite(amarelo, HIGH);
  digitalWrite(vermelho, LOW);
  delay(2000);

  // Vermelho ligado
  digitalWrite(verde, LOW);
  digitalWrite(amarelo, LOW);
  digitalWrite(vermelho, HIGH);
  delay(3000);
}
```

---

# 📌 Explicação rápida do Semáforo

* `pinMode()` define os pinos como saída
* `digitalWrite()` liga ou desliga o LED
* `delay()` define o tempo que cada luz fica ligada
* `HIGH` liga o LED
* `LOW` desliga o LED

---

# ⚠️ Observações importantes

✅ Sempre coloque `;` no final das linhas
✅ Sempre use `HIGH` e `LOW` corretamente
✅ Sempre defina o pino com `pinMode()` antes de usar
✅ Faça comentários no código para facilitar o entendimento
✅ Salve seus projetos e envie para o GitHub como exemplo

---

# 📌 Conclusão

O Arduino é uma excelente ferramenta para aprender e desenvolver projetos de eletrônica e programação, podendo ser aplicado em automação, robótica, IoT e educação.

Com poucos comandos básicos já é possível criar projetos completos e úteis.

