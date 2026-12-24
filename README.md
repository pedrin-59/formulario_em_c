# Formulário de Cadastro em C

Aplicação desktop para Windows, escrita em C com a API nativa do Windows (Win32), que permite cadastrar pessoas com nome, estado civil e sexo.

## Funcionalidades

- **Nome:** campo de texto livre.
- **Estado civil:** ComboBox com as opções Solteiro, Casado, Divorciado e Viúvo.
- **Sexo:** RadioButton com as opções Masculino e Feminino.
- **Salvar:** grava o cadastro em `cadastro.txt`. Não permite salvar com o nome vazio.
- **Listar:** mostra todos os cadastros salvos em uma caixa de mensagem.
- **Limpar:** restaura os campos para o estado inicial.

## Formato do arquivo

Os dados são gravados no arquivo `cadastro.txt`, criado na mesma pasta do executável, com um cadastro por linha no formato:

```
nome;estado civil;sexo
```

Exemplo:

```
Maria Silva;Casado;Feminino
João Souza;Solteiro;Masculino
```

## Ambiente de desenvolvimento

Desenvolvido no CLion, com o toolchain MinGW-w64 no Windows e build via CMake.

## Pré-requisitos

- Windows
- Compilador GCC para Windows, como o [MinGW-w64](https://www.mingw-w64.org/) ou o [TDM-GCC](https://jmeubank.github.io/tdm-gcc/)

## Como compilar

No terminal (Prompt de Comando ou PowerShell), dentro da pasta do projeto:

```bash
gcc main.c -o cadastro.exe -mwindows
```

A opção `-mwindows` evita que o console apareça junto com a janela.

Também é possível abrir a pasta no CLion, selecionar o toolchain MinGW e compilar pelo botão de build (ou Ctrl+F9).

## Como executar

```bash
cadastro.exe
```

Ou dê dois cliques no arquivo `cadastro.exe`.

## Limitações conhecidas

- O separador `;` não é tratado: se o nome contiver `;`, o registro fica ambíguo na leitura.
- A função Listar mostra no máximo cerca de 10 000 caracteres de texto; cadastros além desse limite não aparecem.
- O código usa a codificação padrão do sistema, então acentos podem aparecer incorretamente em alguns ambientes.

## Licença

Projeto de estudo, sem licença definida.
