# Lua → Python

<div class="hero" markdown="1">

<p class="eyebrow">COMPILADORES 1 · UNB / FCTE · 2026.2</p>

## Da linguagem à execução

Um transpilador construído em C++17, Flex e Bison. Esta documentação reúne a especificação, a implementação, os testes e a trajetória do Grupo 2 durante o semestre.

[Executar o compilador](guia/instalacao.md){ .md-button .md-button--primary }
[Acompanhar as semanas](gestao/cronograma.md){ .md-button }

</div>

<div class="grid cards" markdown="1">

- **Projeto e equipe**

    Objetivos, responsabilidades, requisitos e limites do subconjunto Lua.

    [Conhecer o projeto](projeto/visao-geral.md)

- **18 semanas de trabalho**

    Calendário de 10 de agosto a 9 de dezembro, com evidências do histórico.

    [Consultar o cronograma](gestao/cronograma.md)

- **P1 · P2 · T · C**

    Prazos, critérios, materiais disponíveis e preparação para a entrega.

    [Ver os pontos de controle](entregas/index.md)

- **Arquitetura e qualidade**

    Léxico, parser, AST, semântica, geração Python, testes e Valgrind.

    [Explorar a implementação](tecnico/arquitetura.md)

</div>

## O que o compilador faz

O **lua2py** recebe um programa escrito em um subconjunto de **Lua** e produz um arquivo **Python** que pode ser executado separadamente. Essa tradução entre linguagens de programação é chamada de **transpilação**. O projeto implementa as etapas de um compilador usando C++17, Flex e Bison.

```text
Código Lua → tokens → árvore sintática (AST) → análise semântica → código Python
```

O Flex reconhece palavras-chave, nomes, números e operadores. O parser Bison verifica como esses elementos se combinam e constrói a AST, uma árvore que representa comandos e expressões. Em seguida, o compilador resolve os nomes das variáveis e funções nos respectivos escopos e faz as verificações semânticas implementadas. Por fim, percorre a árvore para gerar Python.

O subconjunto inclui variáveis locais e globais, expressões, condicionais, laços, funções, recursão, retornos múltiplos e tabelas. A tradução inclui um **runtime de apoio no próprio arquivo gerado**, responsável por adaptar comportamentos de Lua: por exemplo, `0` e a string vazia são verdadeiros em condições, e sequências em tabelas usam índices a partir de 1.

### Um exemplo na prática

Salve este programa como `entrada.lua`:

```lua
local total = 0
for i = 1, 5 do
    total = total + i
end
print(total)
```

Com o compilador já construído, traduza o programa e execute o resultado:

```bash
./build/lua2py entrada.lua -o saida.py
python3 saida.py
```

O programa imprime **15**. A primeira linha gera `saida.py`; a segunda executa esse arquivo com Python. O executável também aceita entrada padrão e pode enviar o código gerado à saída padrão. Erros identificados durante a compilação são enviados à saída de erro, com código de retorno 1.

O projeto cobre um subconjunto da linguagem: recursos como `require`, metatabelas e corrotinas estão fora do escopo. Consulte o [escopo da linguagem](projeto/escopo.md), os [exemplos](guia/exemplos.md) e o [guia de instalação](guia/instalacao.md) para preparar e executar seus programas.

## Equipe

<div class="team-grid">
<div class="team-card"><a href="https://github.com/Camile0318"><img src="assets/Camille.jpg" alt="Foto de Camile" width="140" height="140" loading="lazy"><br><strong>Camile</strong></a><br><span>@Camile0318</span></div>
<div class="team-card"><a href="https://github.com/Giih-martins"><img src="assets/Giovana.jpeg" alt="Foto de Giovana Martins de Brito" width="140" height="140" loading="lazy"><br><strong>Giovana Martins de Brito</strong></a><br><span>@Giih-martins</span></div>
<div class="team-card"><a href="https://github.com/Joaolramos"><img src="assets/JoaoR.jpg" alt="Foto de João Ramos" width="140" height="140" loading="lazy"><br><strong>João Ramos</strong></a><br><span>@Joaolramos</span></div>
<div class="team-card"><a href="https://github.com/PVictorMSI"><img src="assets/Paulo.jpeg" alt="Foto de Paulo Victor Mendes Silva" width="140" height="140" loading="lazy"><br><strong>Paulo Victor Mendes Silva</strong></a><br><span>@PVictorMSI</span></div>
<div class="team-card"><a href="https://github.com/ChickRicks"><img src="assets/Ricardo.jpeg" alt="Foto de Ricardo" width="140" height="140" loading="lazy"><br><strong>Ricardo</strong></a><br><span>@ChickRicks</span></div>
</div>

[Responsabilidades completas](projeto/equipe.md) · [Fork de documentação](https://github.com/Joaolramos/GRUPO2-COMP2026.2) · [Repositório original](https://github.com/PVictorMSI/GRUPO2-COMP2026.2) · [Projects](https://github.com/users/PVictorMSI/projects/1/views/6)
