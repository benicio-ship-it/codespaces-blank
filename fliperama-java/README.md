# Fliperama em Java (MeuApp v5.0)

**Autor:** Benicio Cordeiro | **Data:** 07/12

## O que é
Um sistema de fliperama no terminal, desenvolvido para a disciplina 2026-PCAP. Ele cadastra jogadores em fichas (classe `Jogador`, com apelido e partidas), roda os jogos "Adivinhe o Número" e "Pedra, Papel e Tesoura" contando as partidas de cada jogador, e salva tudo automaticamente em arquivo. É a evolução do Fliperama v4.0 em C++: o que antes eram dois `vector` paralelos agora é um `ArrayList<Jogador>`, e o cadastro ganhou exclusão e validação do apelido.

## Como compilar e rodar
```
javac Fliperama.java
java Fliperama
```

## Arquivos
- `Fliperama.java`: código-fonte único, com a classe `Jogador`, o menu validado, cadastro, exclusão, listagem, os dois jogos e a leitura/gravação do arquivo.
- `jogadores.csv`: um jogador por linha, com o apelido e o total de partidas separados por vírgula (exemplo: `ana,3`).
- `.gitignore`: contém a linha `*.class`, para não versionar arquivos compilados.
- `README.md`: este arquivo.

## C++ x Java: o que mudou
| O que é | No Fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| Gravar no arquivo | `ofstream arquivo(ARQUIVO);` (66) | `PrintWriter arquivo = new PrintWriter(ARQUIVO);` (75) |
| Arquivo que não existe | `ifstream` abre mesmo assim e o `while` não repete (75-79) | `if (!arquivo.exists()) return 0;` (92-94) |
| Lista passada ao método | `vector<string> &apelidos` (54) | `ArrayList<Jogador> jogadores`, sem nada (63) |
| Dados do jogador | dois `vector` paralelos: `apelidos` e `partidas` (65) | uma ficha, a classe `Jogador` (15-18) |
| Comparar texto | `apelidos[i] == procurado` (58) | `.equals(procurado)` (67) |
| Número digitado errado | `cin.fail()`, `cin.clear()` e `cin.ignore()` (36-38) | `teclado.hasNextInt()` e `nextLine()`