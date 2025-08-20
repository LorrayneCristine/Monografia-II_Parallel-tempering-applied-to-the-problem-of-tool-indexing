# Parallel tempering aplicado ao problema de indexação de ferramentas (TIP)

Este repositório traz uma implementação da meta-heurística **Parallel Tempering** aplicada ao **Problema de Indexação de Ferramentas (Tool Indexing Problem — TIP)** em máquinas CNC.  
O objetivo é **minimizar o custo de trocas de ferramentas** no trocador automático, otimizando a **alocação das ferramentas em slots** da torreta com base em uma **matriz de frequência** de pares de ferramentas utilizados consecutivamente.

A API original de PT utilizada como base está disponível em: **https://github.com/ALBA-CODES/PTAPI**.

---

## 📂 Instâncias

As instâncias ficam em `instances/` e **não** contêm “sequências de operações”. Cada arquivo de instância fornece:

- **número de ferramentas** \(n_f\),
- **número de slots** \(C\),
- **uma formação inicial** (arranjo inicial de ferramentas na torreta, que pode ser ignorada dependendo do modo),
- **matriz de frequência \(M\)** de dimensão \(n_f \times n_f\) (simétrica), onde \(M_{i,j}\) indica quantas vezes o par \((f_i, f_j)\) ocorre consecutivamente nas operações do problema.

O repositório inclui diversos conjuntos de instâncias (por exemplo, **anjos**, **y**, **o**, **s**, **sko**, entre outros).

---

## ⚙️ Compilação

Pré-requisitos: ambiente Linux/Unix com **g++** e **pthread**.

```
g++ source/example/mainTIP.cpp source/example/TIP.cpp \
    -Iinclude -std=c++20 -Wall -Wno-unused-result -O3 -pthread -o binTIP 
```


## ▶️ Execução

### 🔹 Modo simples  
Usa os **valores padrão** definidos no código:

```
./binTIP instances/'nomeinstancia'.txt
```


### 🔹 Modo configurável 
Modo configurável (parâmetros opcionais para explorar variações):
```

./binTIP instances/'nomeinstancia'.txt \
  --MODE 3 \
  --MOV_TYPE 4 \
  --TEMP_INIT 0.01 \
  --TEMP_FIM 20.0 \
  --MCL 400 \
  --TEMP_DIST 2 \
  --TYPE_UPDATE 2 \
  --TEMP_UPDATE 4
```
  
Observação: todos os parâmetros são opcionais.
Caso não sejam informados, a execução utiliza os valores padrão do código (mostrados acima).
As demais possibilidades estão descritas a seguir.

## 🔧 Parâmetros configuráveis

| Parâmetro              | Valores possíveis | Descrição |
|------------------------|------------------|-----------|
| `TEMP_DIST`            | {1, 2, 3, 4}     | Distribuição de temperatura¹ |
| `MOV_TYPE`             | {1, 2, 3, 4}     | Tipo de movimento² |
| `MODE`                 | {1, 2} (+3)      | Tipo de solução inicial³ |
| `TYPE_UPDATE`          | {1, 2, 3}        | Ajuste dinâmico de temperatura⁴ |
| `TEMP_UPDATE`          | {3, 4, 5}        | Frequência de ajuste⁵ |
| `TEMP_INIT`, `TEMP_FIM`| valores reais    | Temperaturas inicial e final |
| `MCL`                  | inteiro          | Tamanho da cadeia de Markov por etapa |
| `PTL`                  | inteiro          | Número total de etapas do PT |

---

### 📘 Detalhes

¹ **Distribuição de temperatura (`TEMP_DIST`)**  
- 1 — Linear  
- 2 — Linear inversa  
- 3 — Exponencial  
- 4 — Progressão geométrica  

² **Tipo de movimento (`MOV_TYPE`)**  
- 1 — *Swap*  
- 2 — *Insertion*  
- 3 — Inversão  
- 4 — Combinação estocástica  

³ **Tipo de solução inicial (`MODE`)**  
- 1 — Geração inicial aleatória  
- 2 — Geração inicial mista  
- **Extra nesta implementação:** `MODE=3` (híbrido), que combina construção gulosa e aleatória em réplicas específicas.  

⁴ **Tipo de ajuste de temperatura (`TYPE_UPDATE`)**  
- 1 — Alvo de 23% de aceitação  
- 2 — Igualar taxas de aceitação entre adjacentes  
- 3 — Otimização com feedback (*feedback-optimized*), maximizando *round-trip*  

⁵ **Frequência de ajuste (`TEMP_UPDATE`)**  
- Define o intervalo de atualização térmica como divisor de `MCL`.  
  Exemplo: `TEMP_UPDATE=4` → ajusta a cada `MCL/4` passos.  

 
 

