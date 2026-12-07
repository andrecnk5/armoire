# Armoire Central — do zero ao primeiro teste no Windows 11

Este guia é para quem já conhece um pouco de programação, mas nunca preparou um projeto no próprio computador. Você não precisa conhecer todos os comandos de Git ou Expo para começar.

**Objetivo:** baixar o projeto, abrir no VS Code e ver o site ou aplicativo funcionando.

> Faça uma etapa de cada vez. Se aparecer um erro, não continue para a próxima etapa. Guarde a mensagem e peça ajuda ao professor.

## 1. Escolha o que vai fazer

| Quero trabalhar com... | Preciso instalar |
| --- | --- |
| Site (Web) | Git, VS Code e extensão Live Server |
| Aplicativo (Mobile) | Git, VS Code, Node.js e Expo Go no Android |

Não precisa instalar Docker, WSL, banco de dados ou Android Studio para seguir este guia. Se você trabalha com banco de dados, combine o ambiente com o professor.

Se quer apenas mostrar o aplicativo pronto, pule para a [seção 9](#9-demonstrar-com-o-apk-aprovado).

## 2. Instale os programas

Use os sites oficiais. Se um programa já estiver instalado, não instale outra cópia.

1. **[Git for Windows](https://git-scm.com/install/windows):** baixe o instalador adequado ao seu Windows. Mantenha as opções padrão, incluindo Git Credential Manager.
2. **[Visual Studio Code](https://code.visualstudio.com/download):** escolha a versão Windows User Installer adequada ao seu computador. Se oferecida, mantenha a opção de adicionar ao PATH (permite abrir o editor pelo terminal).
3. **Somente Mobile — [Node.js](https://nodejs.org/en/download):** a referência do projeto é **26.13.1 LTS**. Use o instalador Windows dessa versão, disponível também no [arquivo oficial de versões](https://nodejs.org/dist/v26.13.1/). O npm vem junto. Se já tiver Node 22.13+, 24.3+ ou 26.13.1+ dentro dessas linhas principais, consulte o professor antes de trocar.

Caso precise de senha de administrador que não possui, peça ajuda. Depois de instalar, feche todas as janelas do VS Code e do terminal e abra novamente.

## 3. Confira se deu certo

Abra o menu Iniciar, procure **Windows PowerShell** e abra normalmente, sem selecionar administrador.

Digite um comando por vez e pressione Enter. Não copie o texto `PS C:\Users\...` que aparece antes do comando.

```powershell
git --version
code --version
```

Para Mobile, confira também:

```powershell
node --version
npm.cmd --version
```

Cada comando deve mostrar uma versão. Se disser que o comando não foi reconhecido, feche e abra o terminal novamente. Se continuar, peça ajuda antes de prosseguir.

## 4. Prepare uma pasta e baixe o projeto

O Git baixa uma cópia do projeto e permite acompanhar as alterações da equipe. Essa cópia é chamada de clone.

No PowerShell, execute:

```powershell
New-Item -ItemType Directory -Path "$HOME\Projetos" -Force
Set-Location "$HOME\Projetos"
Test-Path .\armoire
```

Se o último comando mostrar `True`, já existe uma pasta com esse nome. **Não apague nem clone por cima.** Peça ao professor para conferir a tentativa anterior. Se mostrar `False`, continue:

```powershell
git clone https://github.com/andrecnk5/armoire.git
```

Espere o comando terminar sem erros. Depois:

```powershell
Set-Location .\armoire
git status --short --branch
code .
```

O Git deve indicar `main` sem arquivos alterados, e o VS Code deve abrir a pasta do projeto. Se aparecer uma pergunta de confiança do editor, confira se é a pasta que acabou de baixar.

> O endereço acima é público: não é preciso ter permissão de escrita para baixar. Para enviar mudanças, use sua própria conta GitHub e aceite o convite do professor.

## 5. Conheça as pastas

| Pasta | O que contém |
| --- | --- |
| `front-end` | Site: páginas HTML, estilos, JavaScript e imagens |
| `mobile` | Aplicativo: telas, imagens e dependências |
| `docs` | Guias do projeto |

Para o primeiro teste, fique na `main`, que reúne as duas aplicações. Antes de editar, combine com o professor se deve usar `in_dev_front-end` ou `in_dev_mobile`. Uma branch é uma linha de trabalho separada no Git.

## 6. Se você vai trabalhar no site

### Instale o Live Server

No VS Code, pressione **Ctrl+Shift+X**, procure **Live Server** de **Ritwick Dey** e clique em Install.

### Abra o site

1. No painel de arquivos do VS Code, abra a pasta `front-end`.
2. Clique com o botão direito em `index.html`.
3. Escolha **Open with Live Server**.

O navegador deve abrir o site, normalmente em `http://127.0.0.1:5500/front-end/index.html`. A porta pode variar.

Teste a página inicial, o catálogo, os detalhes de um produto e o carrinho. Para encerrar, clique na indicação da porta na barra inferior do VS Code.

**Pronto!** Não existe comando npm necessário para executar esse site.

## 7. Se você vai trabalhar no aplicativo

### Baixe as dependências

No VS Code, abra **Terminal → Novo Terminal** e confira que está usando PowerShell. Execute:

```powershell
Set-Location "$HOME\Projetos\armoire\mobile"
Get-Item package.json, package-lock.json
npm.cmd ci
```

O último comando baixa as bibliotecas usadas pelo aplicativo, nas versões registradas no projeto. Pode levar algum tempo. Se terminar com erro, não continue. Não apague o package-lock.json nem troque o comando por npm install.

### Inicie o aplicativo

Ainda na pasta mobile, execute:

```powershell
npx.cmd expo start
```

Deve aparecer um QR Code no terminal. Mantenha o terminal aberto.

### Abra no celular Android

1. Instale o **Expo Go** oficial, compatível com o SDK 57 do projeto ([orientações do Expo](https://docs.expo.dev/get-started/set-up-your-environment/)).
2. Conecte o celular e o notebook à mesma rede Wi-Fi.
3. Abra o Expo Go e leia o QR Code.
4. Teste a tela inicial, o catálogo e os detalhes dos produtos.

Se o Windows solicitar acesso de rede para Node.js, permita somente na rede confiável. Não desligue o firewall.

Para encerrar, pressione **Ctrl+C** no terminal do notebook.

> Se o Expo Go disser que a versão é incompatível, não atualize o projeto por conta própria. Informe o professor. O APK pronto é uma alternativa para demonstrar, mas não substitui o ambiente de desenvolvimento.

## 8. Trabalhar em equipe

Antes de editar, abra um terminal na raiz do projeto:

```powershell
Set-Location "$HOME\Projetos\armoire"
git status --short --branch
```

Se não houver arquivos alterados e o professor confirmar sua branch, execute **apenas um** dos comandos:

```powershell
git switch in_dev_front-end
```

ou

```powershell
git switch in_dev_mobile
```

Para atualizar sua branch antes de começar a trabalhar, com os arquivos sem alterações:

```powershell
git pull --ff-only
```

Se aparecer conflito ou erro, pare. Não use comandos que apagam mudanças ou forçam envio.

Para registrar e enviar alterações autorizadas, consulte o [guia complementar de Git](GUIA-GIT.md). Use seu nome e sua conta, nunca os dados do professor.

## 9. Demonstrar com o APK aprovado

Se a intenção é somente abrir o aplicativo pronto no Android, não precisa instalar Git, Node.js nem Expo Go.

- [Registro da build aprovada C5-R4](https://expo.dev/accounts/andrecnk5/projects/armoire_central/builds/7cb0545e-da65-4748-b6aa-0c4194e04297)
- [Baixar APK](https://expo.dev/artifacts/eas/5r_Kg7ciOsvWifWT4ytKrfskbxdqjWFiYED8dbeFxyQ.apk)

Confirme a origem e o arquivo com o professor antes de instalar. O tamanho esperado é 131.908.719 bytes; o SHA-256 e o procedimento de conferência estão no [guia técnico](HOW-TO-TECNICO.md#9-demonstrar-com-o-apk-aprovado). O catálogo local funciona sem o notebook ligado, conforme os testes históricos documentados.

## 10. Se algo der errado

| O que aconteceu | O que fazer |
| --- | --- |
| Git, Code ou Node não reconhecido | Feche e reabra o terminal; confira a instalação. |
| Pasta armoire já existe | Preserve a pasta e peça ajuda. |
| Erro invalid path no Git | Pode ser uma cópia antiga do projeto. Envie o erro ao professor. |
| Erro npm.ps1 | Use npm.cmd e npx.cmd conforme este guia. |
| npm ci falhou | Envie a mensagem e a versão do Node. |
| QR não conecta | Confira Wi-Fi, servidor aberto e versão do Expo Go. |
| Live Server não aparece | Confira a extensão e reabra o VS Code. |

Ao pedir ajuda, envie o comando executado, a mensagem de erro e diga se está trabalhando com Web ou Mobile. Não envie senhas, tokens ou dados pessoais.

## 11. Checklist final

- [ ] Instalei somente os programas necessários.
- [ ] Os comandos de versão funcionam.
- [ ] O projeto abriu no VS Code.
- [ ] Consegui abrir o site ou iniciar o aplicativo.
- [ ] Sei qual branch o professor autorizou para editar.

**Importante:** o Armoire é um projeto acadêmico. Pagamentos, pedidos e algumas integrações são demonstrativos ou ainda não validados. Não use dados pessoais reais para testar.

---

**Para o professor:** [guia técnico complementar](HOW-TO-TECNICO.md) · [assistente opcional](../scripts/setup-windows.ps1) · [roteiro de teste Windows](TESTE-VM-WINDOWS11.md). O procedimento atualizado ainda precisa de confirmação prática em Windows 11.
