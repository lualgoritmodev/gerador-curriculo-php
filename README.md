# Gerador de currículo em PHP

Aplicação web que reúne cadastro, login, preenchimento de currículo e geração de PDF. Foi criada para reunir as informações do currículo em um formulário e gerar um documento a partir dos dados cadastrados.

## Estrutura

- [cadastro.php](cadastro.php) e [login.php](login.php) oferecem as telas de cadastro e acesso.
- [preencherCurriculo.php](preencherCurriculo.php) e [actionCurriculo.php](actionCurriculo.php) recebem e processam o formulário.
- [exibirCurriculo.php](exibirCurriculo.php) gera o PDF com mPDF.
- [modelo](modelo) reúne a conexão, as classes de dados e os DAOs. O esquema MySQL está em [bd_curriculo](bd_curriculo).

É uma aplicação PHP tradicional com páginas renderizadas no servidor e persistência via PDO. O Composer registra as dependências de PDF.

## Como explorar localmente

Importe o esquema SQL em um banco MySQL de teste, ajuste a conexão em `modelo/conexao.class.php` para esse ambiente e sirva a pasta com PHP. Depois, crie um usuário de teste, preencha o formulário com uma experiência fictícia e abra a visualização do PDF. As bibliotecas usam versões da época do projeto. Em PHP recente pode ser necessário revisar a compatibilidade.

## Origem

Projeto registrado em fevereiro de 2022 na minha [conta anterior](https://github.com/lualgoritmo/projeto_gerador_curriculo). Migrei para reunir meu histórico de desenvolvimento na conta atual.
