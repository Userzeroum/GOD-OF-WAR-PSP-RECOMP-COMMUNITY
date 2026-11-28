# GOD OF WAR: GHOST OF SPARTA — PC RECOMPILATION

<p align="center">
  **Um projeto comunitário de recompilação de God of War: Ghost of Sparta para Windows.**
</p>

<p align="center">
  ![Platform](https://img.shields.io/badge/Platform-Windows-blue)
  ![Architecture](https://img.shields.io/badge/Architecture-x64-lightgrey)
  ![Status](https://img.shields.io/badge/Status-Experimental-orange)
  ![License](https://img.shields.io/badge/Project-Open%20Source-green)
</p>

---

## Sobre o projeto

**GOD OF WAR: GHOST OF SPARTA — PC RECOMPILATION** é um projeto independente e comunitário que busca tornar possível executar *God of War: Ghost of Sparta*, originalmente lançado para PlayStation Portable (PSP), em computadores Windows por meio de recompilação.

A proposta é estudar e desenvolver uma implementação para PC, utilizando tecnologias modernas de desenvolvimento de software.

O objetivo é construir uma experiência nativa no Windows, sem depender exclusivamente da execução tradicional do jogo em um emulador de PSP.

Este projeto é experimental e está em desenvolvimento. Nem todas as funcionalidades foram validadas.

## Objetivos

- Desenvolver uma versão executável para Windows.
- Trabalhar na recompilação do código do jogo.
- Implementar e aprimorar os sistemas necessários para sua execução.
- Melhorar a compatibilidade com diferentes configurações de hardware.
- Investigar problemas de desempenho, áudio, vídeo e controles.
- Incentivar a colaboração e o desenvolvimento comunitário.

## Estado do desenvolvimento

| Componente | Situação |
|---|---|
| Reconhecimento da edição regional NPHG00092 | Implementado no ambiente de desenvolvimento |
| Análise de funções do executável | Testada |
| Recompilação de funções | Testada |
| Compilação para Windows x64 | Testada internamente |
| Inicialização do jogo | Em validação |
| Renderização gráfica | Em testes |
| Áudio | Em testes |
| Reprodução de vídeos | Em testes |
| Controles | Pendente de validação completa |
| Sistema de salvamento | Pendente de validação completa |
| Campanha completa | Não confirmada |

**Atenção:** testes isolados não significam que o jogo inteiro esteja funcionando corretamente.

## Requisitos de sistema

Os requisitos abaixo são estimativas iniciais para orientar os testes. Ainda não representam uma configuração mínima oficialmente validada.

### Requisitos mínimos estimados

- Windows 10 ou Windows 11 de 64 bits.
- Processador x64 com pelo menos 4 núcleos.
- 8 GB de memória RAM.
- GPU compatível com o backend gráfico utilizado pelo projeto.
- Espaço livre em SSD.
- Arquivos do jogo.

### Requisitos recomendados estimados

- Windows 11 de 64 bits.
- Processador moderno com 6 núcleos ou mais.
- 16 GB de memória RAM.
- GPU dedicada moderna e compatível com o backend gráfico.
- SSD com espaço suficiente para o projeto e os arquivos necessários.

O desempenho pode variar significativamente conforme o processador, a GPU, os drivers e o estado atual da recompilação.

## Instalação

### 1. Preparação

Antes de começar, você precisará de:

- Um computador com Windows 10 ou 11 de 64 bits.
- Git para obter os arquivos do projeto.
- Os arquivos necessários de uma cópia legal do jogo.
- Espaço disponível para os arquivos de desenvolvimento e compilação.

### 2. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/Userzeroum/GOD-OF-WAR-PSP-RECOMP-COMMUNITY.git
```

Entre na pasta:

```bash
cd GOD-OF-WAR-PSP-RECOMP-COMMUNITY
```

### 3. Obter os arquivos do projeto

O repositório ainda não disponibiliza uma versão pública compilada ou todos os arquivos necessários para realizar uma instalação funcional.

Acompanhe as atualizações do projeto para obter instruções de compilação e execução quando elas forem publicadas.

## Compilação a partir do código-fonte

A compilação para Windows x64 foi testada anteriormente no ambiente de desenvolvimento.

A configuração de desenvolvimento utiliza ferramentas como:

- C/C++.
- CMake.
- Ninja.
- LLVM/Clang ou MSVC.
- SDL3.

As versões exatas, opções de compilação e comandos definitivos serão documentados quando a estrutura completa do código-fonte estiver publicada e validada neste repositório.

**Não execute comandos de compilação encontrados em documentação de outros projetos sem verificar se correspondem a esta versão.**

## Arquivos do jogo

Este projeto não fornece:

- ISO ou imagem do jogo.
- EBOOT.BIN original.
- Arquivos de áudio proprietários.
- Texturas ou modelos originais.
- Outros arquivos protegidos por direitos autorais.

Cada usuário é responsável por possuir legalmente os arquivos necessários e utilizá-los de acordo com a legislação aplicável.

## Solução de problemas

Como o projeto ainda é experimental, alguns problemas podem ocorrer.

| Problema | Orientação |
|---|---|
| O executável não inicia | Verifique os requisitos e dependências da versão utilizada |
| Erros de compilação | Confira a versão das ferramentas e a configuração do ambiente |
| Problemas gráficos | Verifique os drivers e a compatibilidade da GPU |
| Áudio com interrupções | Registre os logs de áudio para análise |
| Desempenho abaixo do esperado | Registre FPS, tempo de quadro e utilização do hardware |
| Travamentos | Reproduza o problema e compartilhe o log correspondente |

Ao abrir um problema no GitHub, informe:

- Sistema operacional.
- Processador e placa de vídeo.
- Memória RAM.
- Versão do projeto.
- Etapas para reproduzir o problema.
- Logs completos, quando disponíveis.

## Contribuição

Contribuições da comunidade são bem-vindas.

Você pode ajudar com:

- Relatórios de bugs.
- Testes de compatibilidade.
- Melhorias de desempenho.
- Correções no código.
- Documentação.
- Análise técnica dos sistemas do jogo.

Antes de enviar alterações, procure manter o foco na estabilidade, compatibilidade e organização do projeto.

## Aviso legal

Este é um projeto independente, comunitário e exclusivamente educacional.

**Não somos afiliados, patrocinados, autorizados ou oficialmente associados à Sony Interactive Entertainment ou à Santa Monica Studio.**



O projeto não distribui arquivos proprietários do jogo.

O usuário é inteiramente responsável por possuir legalmente os arquivos utilizados e respeitar os direitos autorais aplicáveis.

O uso do software é por conta e risco do usuário. Não há garantia de funcionamento, compatibilidade, estabilidade ou desempenho.


---

<p align="center">

**GOD OF WAR: GHOST OF SPARTA — PC RECOMPILATION**

*Um projeto independente de pesquisa, desenvolvimento e preservação técnica.*

</p>
