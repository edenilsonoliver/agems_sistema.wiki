# 📘 1. CONCEITOS BÁSICOS
Termo	O que é	Para que serve
Repositório (repo)	É o projeto versionado, local (sua máquina) e remoto (GitHub).	Guarda o histórico completo do código.
Branch	Uma “linha de trabalho” separada.	Permite desenvolver sem afetar o código principal.
Commit	Um “salvamento” de alterações.	Cria um ponto de restauração no tempo.
Merge	Combina o código de duas branches.	Usa-se para unir desenvolvimentos.
Tag	Um marcador fixo (snapshot).	Marca versões estáveis, tipo “v1.0.0”.
Pull	Baixa as últimas atualizações do GitHub.	Evita trabalhar com código desatualizado.
Push	Envia suas alterações para o GitHub.	Atualiza o repositório remoto.

# 🌳 2. ESTRUTURA DE BRANCHES DO PROJETO

O fluxo que você vai usar é o Git Flow Simplificado, ideal para equipes pequenas e projetos com releases periódicos.

main         ← código em produção (estável)
│
├── develop  ← código em desenvolvimento (testado)
│
├── feature/xxxx   ← novas funcionalidades
│
└── hotfix/xxxx    ← correções urgentes de versões antigas

# 🧱 3. FLUXO GERAL DE TRABALHO
💡 Regra de ouro:

“Nunca trabalhe diretamente na main.”

🔁 Ciclo padrão de desenvolvimento:
Etapa	Branch	Ação	Comando principal
1️⃣ Pegar as últimas versões	main / develop	Atualizar localmente	git pull origin main e git pull origin develop
2️⃣ Criar uma nova funcionalidade	feature	Criar uma branch nova	git checkout -b feature/nome-funcionalidade develop
3️⃣ Trabalhar normalmente	feature	Codar e fazer commits	git add . && git commit -m "Mensagem clara"
4️⃣ Enviar a feature para o GitHub	feature	Subir alterações	git push origin feature/nome-funcionalidade
5️⃣ Finalizar e integrar a feature	develop	Fazer merge	git checkout develop && git merge feature/nome-funcionalidade
6️⃣ Publicar versão estável	main	Merge da develop e criar tag	git checkout main && git merge develop && git tag -a vX.X.X -m "Descrição"
7️⃣ Subir tudo pro remoto	todas	Enviar ao GitHub	git push origin main && git push origin vX.X.X

# 🧩 4. ROTINA DIÁRIA DE UM DESENVOLVEDOR
Todo início do dia:
- git checkout develop
- git pull origin develop


💡 Isso garante que você está com a versão mais atual do time.

Criar sua branch de trabalho:
git checkout -b feature/nova-tela-login develop


Crie sempre a partir da develop, nunca da main.

Trabalhar e salvar progressos:
git add .
git commit -m "Implementa tela de login com autenticação"

Subir pro GitHub:
git push origin feature/nova-tela-login

Finalizar a feature:

Depois de testar:

git checkout develop
git pull origin develop
git merge feature/nova-tela-login
git push origin develop

# 🧱 5. LANÇAR UMA NOVA VERSÃO ESTÁVEL

Quando develop estiver testada e pronta pra ir pra produção:

git checkout main
git pull origin main
git merge develop
git push origin main


Agora crie a tag:

git tag -a v0.0.7 -m "Versão 0.0.7 - ajustes no módulo de obrigações"
git push origin v0.0.7


💡 As tags são imutáveis, servem como “pontos de restauração”.

# 🔒 6. COMO EVITAR PROBLEMAS EM EQUIPE
⚙️ Regras de ouro de colaboração:

Sempre dê pull antes de começar a trabalhar

git pull origin develop


Nunca edite a mesma branch que outro dev está usando.

Cada dev cria sua própria feature/nomedev-funcionalidade.

Evite commits genéricos.

Escreva mensagens claras, exemplo:

git commit -m "Corrige cálculo do TFG no módulo de gás"


Resolva conflitos localmente.

Se houver conflito no merge, o VS Code mostra os trechos.
Mantenha a parte correta e salve antes de fazer o commit.

Valide antes de mesclar na main.

Tudo deve passar primeiro pela develop.

Nunca use --force sem saber o que está fazendo.

Esse comando pode apagar o trabalho de outros.

# 🔁 7. ATUALIZANDO SUA BRANCH LOCAL

Caso alguém do time tenha feito alterações:

# estando na develop ou na sua feature
git pull origin develop


Se aparecer conflito:

O VS Code mostrará as diferenças (conflict markers);

Escolha qual código manter, salve e:

git add .
git commit -m "Resolve conflito de merge"
git push

# 🏷️ 8. TRABALHANDO COM TAGS (VERSÕES)
Criar uma nova versão:
git tag -a v0.0.7 -m "Descrição"
git push origin v0.0.7

Listar versões:
git tag

Ver detalhes de uma versão:
git show v0.0.6

Criar uma branch a partir de uma versão antiga:
git checkout -b hotfix/v0.0.6-fix v0.0.6

# 🧠 9. DICAS DE BOAS PRÁTICAS

✅ Sempre comece do develop
✅ Faça commits pequenos e descritivos
✅ Evite mexer no mesmo arquivo que outro dev está editando
✅ Revise seu código antes de mesclar
✅ Marque versões com tags semânticas (ex: v1.2.3)
✅ Use o VS Code pra visualizar branches, commits e merges (canto inferior esquerdo)

# 🔄 10. CICLO DE PUBLICAÇÃO COMPLETO (RESUMO)
feature → develop → main → tag → deploy

Exemplo:
# Cria e trabalha em uma feature
git checkout -b feature/ajuste-relatorio develop
git add .
git commit -m "Ajusta layout do relatório"
git push origin feature/ajuste-relatorio

# Mescla na develop
git checkout develop
git pull origin develop
git merge feature/ajuste-relatorio
git push origin develop

# Publica nova versão estável
git checkout main
git pull origin main
git merge develop
git tag -a v0.0.7 -m "Versão 0.0.7 - ajustes em relatórios"
git push origin main
git push origin v0.0.7

# ⚙️ 11. ESTRUTURA FINAL DE FLUXO VISUAL
(Trabalho diário)
     ↓
feature/nova-funcionalidade
     ↓ merge
develop (ambiente de testes)
     ↓ merge
main (versão estável)
     ↓ tag
v0.0.7 (snapshot da release)

# 💾 12. CHECKLIST DIÁRIO (resumo)

1️⃣ git pull origin develop
2️⃣ git checkout -b feature/...
3️⃣ Trabalhar, git add ., git commit -m
4️⃣ git push origin feature/...
5️⃣ git merge feature/... na develop
6️⃣ git push origin develop
7️⃣ Quando estável, merge pra main
8️⃣ Criar tag nova (git tag -a vX.X.X -m)
9️⃣ git push origin vX.X.X