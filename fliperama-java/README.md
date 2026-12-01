# Fliperama em Java (MeuApp v5.0)

## O que é
Um sistema de fliperama no terminal desenvolvido para a disciplina 2026-PCAP, que gerencia o cadastro de jogadores em fichas (classe `Jogador`), roda os jogos "Adivinhe o Número" e "Pedra, Papel e Tesoura" contabilizando partidas e salva o histórico automaticamente em arquivo. O projeto é a evolução (v5.0) da versão anterior em C++, agora reescrito em Java com orientação a objetos básica, `ArrayList` e persistência via `Scanner` e `PrintWriter`.

## Como compilar e rodar
javac Fliperama.java
java Fliperama

## Arquivos
- Fliperama.java: Código-fonte principal em Java contendo a classe `Jogador`, o menu com validação, os dois jogos e a leitura/gravação do histórico.
- jogadores.csv: Arquivo de texto onde a primeira coluna guarda o apelido do jogador e a segunda coluna guarda o total de partidas jogadas, separados por vírgula.

## C++ x Java: o que mudou
| O que é            | No fliperama.cpp (linha)           | No Fliperama.java(linha) |
| --- | --- | --- |
| guardar um jogador     | `apelidos.push_back(novo)` (l. 87)                     | `jogadores.add(novo)` (l. 114)                                 |
| comparar apelidos      | `apelidos[i] == procurado` (l. 54)                     | `jogadores.get(i).apelido.equals(procurado)` (l. 62)           |
| a funcao que cadastra  | `void cadastrar(vector<string> &apelidos)` (l. 81)     | `static void cadastrar(ArrayList<Jogador> jogadores)` (l. 103) |
| gravar no arquivo      | `ofstream arquivo("jogadores.csv")` (l. 61)            | `PrintWriter arquivo = new PrintWriter(ARQUIVO)` (l. 70)       |
| arquivo que nao existe | `if (!arquivo.is_open()) return;` (l. 72)              | `if (!arquivo.exists()) return;` (l. 87)                       |
| passar lista ao metodo | `void listar(const vector<string> &apelidos)` (l. 92)  | `static void listar(ArrayList<Jogador> jogadores)` (l. 119)    |

## O que o Java decidiu por mim
Em C++, eu precisava usar `&` nos parâmetros para passar o `vector` por referência (senão ele copiava a lista inteira) e gerenciar manualmente a memória; em Java, todo objeto como o `ArrayList` já é passado por referência automaticamente e o coletor de lixo (Garbage Collector) limpa a memória sozinho. Além disso, o Java não permite comparar textos com `==` (obrigando o uso de `.equals()`) e exige declarar `throws IOException` nos métodos que mexem com arquivos para avisar ao compilador que falhas de leitura ou gravação podem ocorrer e serão

## Autoavaliacao
| Criterio                       | Conceito que espero | Onde se prova (arquivo e linha)                                                       |
|---|---|---|
| 1. Estrutura, compilacao e Git |          B          | `Fliperama.java`, linhas 21-25 e 206-226 (menu principal e estrutura da classe)       |
| 2. Cadastro: fichas e lista    |          B          | `Fliperama.java`, linhas 16-19 (`Jogador`), 99-107 (`cadastrar`) e 109-120 (`listar`) |
| 3. Jogos e partidas            |          B          | `Fliperama.java`, linhas 122-149 (`jogarAdivinhe`) e 176-199 (`jogarPedraPapel`)      |
| 4. Persistencia                |          B          | `Fliperama.java`, linhas 70-80 (`salvar`) e 82-97 (`carregar` com `jogadores.csv`)    |
| 5. Documentacao e comparacao   |          B          | `Fliperama.java`, linhas 1-8 (cabeçalho) e este arquivo `README.md`                   |
