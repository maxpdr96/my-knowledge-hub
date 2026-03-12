# Objetivo da aula
Entender como dispositivos são organizados fisicamente ou logicamente dentro de uma rede e quais estruturas são usadas no mundo real.

Ao final desta aula você deverá compreender:
- o que é uma topologia de rede
- os três modelos fundamentais
- como redes reais utilizam essas estruturas
- quais são as vantagens e limitações de cada uma
# 1. O que é Topologia de Rede
Topologia de rede é a forma como os dispositivos estão conectados entre si.

Ela descreve:
- como os dispositivos estão ligados
- como os dados circulam
- como a rede reage a falhas

Podemos pensar na topologia como o **mapa estrutural da rede**.

## Analogia simples
Imagine o sistema de ruas de uma cidade.

Algumas cidades têm:
- ruas principais com várias conexões
- avenidas centrais
- várias rotas alternativas

A topologia de rede é exatamente isso: **o desenho da infraestrutura de comunicação**.

---

# 2. Topologia Bus

## Estrutura

Todos os dispositivos compartilham **um único cabo principal**.

PC1 ---- PC2 ---- PC3 ---- PC4 ---- PC5  
          |  
       cabo principal

## Como funciona
1. Um computador envia um pacote
2. O pacote percorre todo o cabo
3. Todos os dispositivos recebem o sinal
4. Apenas o destinatário correto aceita os dados

## Problemas
- colisões de dados
- baixa escalabilidade
- falha no cabo derruba toda a rede
## Uso histórico
Essa topologia foi muito usada em redes Ethernet antigas (anos 80 e 90).

Hoje praticamente não é mais utilizada.

---

# 3. Topologia Star

## Estrutura

Todos os dispositivos se conectam a um ponto central.

        Switch  
      /   |   \  
    PC1  PC2  PC3  
      \   |   /  
        PC4

O dispositivo central normalmente é:

- um **switch**
- ou um **roteador**

## Como funciona
1. PC1 envia dados
2. os dados chegam ao switch
3. o switch identifica o destino
4. ele encaminha apenas para o dispositivo correto

## Vantagens
- fácil manutenção
- melhor desempenho
- isolamento de falhas

Se um computador parar, a rede continua funcionando.

## Desvantagem
Se o switch central parar, toda a rede para.

## Uso real
Essa é **a topologia mais comum em redes locais (LAN)**.
Sua rede doméstica funciona assim.

---

# 4. Topologia Mesh

## Estrutura

Cada dispositivo pode ter múltiplas conexões com outros dispositivos.

   PC1 -------- PC2  
    |  \        / |  
    |   \      /  |  
    |    \    /   |  
   PC3 -------- PC4

Existem dois tipos:

### Mesh completa

Todos os dispositivos conectados entre si.

### Mesh parcial

Apenas alguns caminhos redundantes.

### Vantagens
- altíssima confiabilidade
- múltiplos caminhos para os dados
- tolerância a falhas

### Desvantagens
- custo alto
- complexidade grande
### Uso real
Backbones da internet usam estruturas semelhantes a mesh.

Isso garante que se um link falhar, o tráfego encontra outro caminho.

---
# 5. Meios de Transmissão
Agora precisamos entender **por onde os dados viajam**.

Existem três meios principais.
## Cabo de cobre (Ethernet)
Muito comum em redes locais.

Velocidades típicas:
- 100 Mbps
- 1 Gbps
- 10 Gbps

Vantagens:
- barato
- confiável
- fácil instalação
## Fibra óptica
Usa **luz para transmitir dados**.

Vantagens:
- altíssima velocidade
- grandes distâncias
- baixa interferência

Usada em:
- datacenters
- backbone da internet
- links entre cidades
## Wireless (sem fio)
Comunicação por ondas de rádio.

Exemplos:
- Wi-Fi
- redes celulares
- Bluetooth

Vantagens:
- mobilidade
- facilidade de uso

Desvantagens:
- interferência
- menor estabilidade

---
# 6. Dispositivos de Rede

## Hub
Equipamento antigo.
Ele simplesmente replica o sinal para todos os dispositivos.
Problema: muito desperdício de rede.
Hoje praticamente não é usado.

## Switch
Dispositivo inteligente que:
- aprende os dispositivos conectados
- envia pacotes apenas para o destino correto

É o **equipamento central das redes locais modernas**.
## Roteador
Conecta redes diferentes.
Exemplo clássico:
sua casa → Internet → servidores

O roteador decide **para onde cada pacote deve ir**.

---

# 7. Dois conceitos fundamentais

## Largura de banda
Quantidade máxima de dados transmitidos por segundo.

Exemplo:
100 Mbps significa que a rede pode transferir até 100 megabits por segundo.
## Latência
Tempo que um pacote leva para ir da origem ao destino.

Exemplo real:

|Latência|Qualidade|
|---|---|
|10 ms|excelente|
|50 ms|boa|
|150 ms|perceptível|
|300 ms|ruim|

Jogos online dependem muito de latência baixa.

---

# 8. Modelo mental da aula
Uma rede pode ser vista como três coisas ao mesmo tempo:
- estrutura física
- meio de comunicação
- dispositivos de encaminhamento

Esses três elementos formam a infraestrutura da comunicação digital.