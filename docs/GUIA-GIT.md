# Git para continuar o trabalho em equipe

Use este guia depois de conseguir abrir o projeto.

### Configurar sua autoria

O assistente pode preencher campos ausentes sem substituir os existentes. Manualmente, primeiro confira:

```powershell
git config --get user.name
git config --get user.email
```

Se não houver valor, use **seu próprio** nome e e-mail. Os textos abaixo são marcadores: substitua-os antes de executar; não copie o nome do orientador. Você pode consultar um endereço `noreply` nas configurações de e-mail da sua conta GitHub.

```powershell
git config --local user.name "SEU NOME DE AUTORIA"
git config --local user.email "SEU EMAIL DE COMMIT"
```

`--local` limita a configuração a esse clone. O e-mail de commit pode aparecer no histórico público. Esses comandos não concedem permissão no GitHub. [Configuração Git oficial](https://docs.github.com/en/get-started/git-basics/set-up-git).

## 6. Git no dia a dia

Antes de mexer em arquivos, entre na **raiz do clone** e leia:

```powershell
git status --short --branch
git branch -vv
```

`M` indica alteração, `??` arquivo não rastreado e `A` inclusão preparada. Se houver trabalho local, não mude de branch nem atualize ainda. Salve os arquivos e discuta com o responsável quais mudanças devem ser registradas. Não apague alterações para “deixar verde”.

Com árvore limpa e responsabilidade confirmada, escolha **um** exemplo:

```powershell
git switch in_dev_front-end
```

Ou, para a equipe mobile:

```powershell
git switch in_dev_mobile
```

`switch` muda os arquivos visíveis para aquela linha de trabalho. Em um clone novo, pode criar o acompanhamento local da branch já existente no `origin`. Se a branch não for encontrada ou houver ambiguidade, pare; não crie outra com nome parecido. [Comportamento oficial do switch](https://git-scm.com/docs/git-switch).

Para atualizar **a branch atual**, somente com árvore limpa e antes de começar novas edições:

```powershell
git status --short --branch
git pull --ff-only
```

`--ff-only` permite apenas avançar para os commits remotos quando não há histórias divergentes. Se aparecer `divergent`, `not possible to fast-forward`, conflito, alteração local ou falha de permissão, **pare e envie o diagnóstico ao professor**. Não tente um pull diferente, force, reset, clean ou rebase para “resolver”. O script utiliza explicitamente `origin` e o nome da branch atual; manualmente, confirme o upstream em `git branch -vv` antes de usar o comando abreviado. [Documentação oficial do pull](https://git-scm.com/docs/git-pull).

### Registrar uma alteração autorizada

Depois de editar apenas seus arquivos, confira o diff. Exemplo web **somente quando esse arquivo tiver uma alteração real autorizada**:

```powershell
git status --short --branch
git diff -- front-end/index.html
git add -- front-end/index.html
git diff --cached --name-status
git diff --cached --check
git diff --cached -- front-end/index.html
```

`diff` mostra diferenças; `add --` prepara somente o caminho escolhido; `--cached` mostra o que entrará no commit. Confirme que não há arquivos de outra pessoa, APK, ZIP novo, senha, token, `.env`, keystore, backup, cache, `node_modules` ou `:Zone.Identifier`. O histórico já contém resíduos antigos; isso não autoriza adicionar outros ou fazer uma limpeza fora da tarefa. Não use `git add .` ou `git add -A` neste fluxo.

Somente depois de conferir e realizar a verificação combinada para a mudança:

```powershell
git commit -m "docs(web): explica o fluxo de demonstracao"
git status --short --branch
git push origin in_dev_front-end
```

A mensagem é exemplo; descreva sua alteração real. No mobile, selecione seus caminhos `mobile/...` e publique somente na `in_dev_mobile`, se autorizado. Não dê push na main por conta própria. Commit é local; push publica. Um push rejeitado é motivo para parar, sem usar força. Peça revisão e integração ao responsável.

