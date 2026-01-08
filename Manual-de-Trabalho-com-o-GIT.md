# 📘 1. CONCEITOS BÁSICOS
- Repositório (repo)	É o projeto versionado, local (sua máquina) e remoto (GitHub).	Guarda o histórico completo do código.
- Branch	Uma “linha de trabalho” separada.	Permite desenvolver sem afetar o código principal.
- Commit	Um “salvamento” de alterações.	Cria um ponto de restauração no tempo.
- Merge	Combina o código de duas branches.	Usa-se para unir desenvolvimentos.
- Tag	Um marcador fixo (snapshot).	Marca versões estáveis, tipo “v1.0.0”.
- Pull	Baixa as últimas atualizações do GitHub.	Evita trabalhar com código desatualizado.
- Push	Envia suas alterações para o GitHub.	Atualiza o repositório remoto.

# ⚙️ 2. VISÃO GERAL DO FLUXO
          ┌────────────────────┐
          │   main (produção)  │
          └────────┬───────────┘
                   │
           merge ← │ → cria nova versão (tag)
                   │
          ┌────────▼──────────┐
          │ develop (integra) │
          └────────┬──────────┘
                   │
         cria →   feature/nome
                   │
                   ▼
         trabalha, commita, push
                   │
          merge → develop → main → tag

# 🧱 3. FLUXO GERAL DE TRABALHO

💡 Regra de ouro: “Nunca trabalhe diretamente na main.”

 🔁 Ciclo padrão de desenvolvimento:
  Etapa	                           Branch	| Ação	                | Comando principal
 1️⃣ Pegar as últimas versões	main / develop	Atualizar localmente	git pull origin main e git pull origin develop

 2️⃣ Criar uma nova funcionalidade	feature	Criar uma branch nova	git checkout -b feature/nome-funcionalidade develop

 3️⃣ Trabalhar normalmente	feature	Codar e fazer commits	git add . && git commit -m "Mensagem clara"

 4️⃣ Enviar a feature para o GitHub	feature	Subir alterações	git push origin feature/nome-funcionalidade

 5️⃣ Finalizar e integrar a feature	develop	Fazer merge	git checkout develop && git merge feature/nome-funcionalidade

 6️⃣ Publicar versão estável	main	Merge da develop e criar tag	git checkout main && git merge develop && git tag -a vX.X.X -m "Descrição"

 7️⃣ Subir tudo pro remoto	todas	Enviar ao GitHub	git push origin main && git push origin vX.X.X

# 🚀 PASSO A PASSO — CICLO DE UMA FEATURE

1️⃣ Atualize sua base local

Antes de qualquer coisa, sempre comece atualizado:
- git checkout develop
- git pull origin develop


Assim você garante que sua develop local está igual à do GitHub.

2️⃣ Crie sua branch de feature

Crie a partir da develop: git checkout -b feature/nome-da-funcionalidade develop


💡 Dica: use nomes claros e curtos, sem espaço.
Exemplo:

- feature/cadastro-usuario
- feature/correcao-upload
- feature/api-tarifas

3️⃣ Trabalhe normalmente

Edite arquivos, crie código, faça testes…

Depois, salve seu progresso:

- git add .
- git commit -m "Implementa nova funcionalidade de cadastro de usuário"


Se quiser várias etapas intermediárias:

- git commit -m "Cria formulário de cadastro"
- git commit -m "Adiciona validação de CPF"
- git commit -m "Integra formulário ao backend"

4️⃣ Envie sua branch pro GitHub

Quando quiser compartilhar com o outro dev ou fazer backup:

- git push origin feature/nome-da-funcionalidade

5️⃣ Integração entre devs (sem conflito)

Agora, Ed e o outro dev podem trabalhar em features diferentes, ao mesmo tempo, sem se atropelar:

Dev	Branch	                   Objetivo
Ed	feature/correcao-upload	   corrigindo upload
Dev 2	feature/ajuste-dashboard   ajustando gráficos

💡 Nenhum interfere no outro, porque cada um está em sua branch.

6️⃣ Quando terminar sua feature

Garanta que sua develop local está atualizada:

- git checkout develop
- git pull origin develop


Traga o código da sua feature pra develop: git merge feature/nome-da-funcionalidade

Teste tudo junto.

Se estiver tudo certo, suba para o GitHub:

- git push origin develop


(Opcional) Apague a branch de feature:

- git branch -d feature/nome-da-funcionalidade
- git push origin --delete feature/nome-da-funcionalidade

7️⃣ Publicar uma nova versão estável

Quando as features estiverem testadas na develop:

- git checkout main
- git pull origin main
- git merge develop
- git push origin main


Depois marque a versão:

- git tag -a v0.0.7 -m "Versão 0.0.7 - novas funcionalidades"
- git push origin v0.0.7

# 💬 COORDENAÇÃO ENTRE 2 DEVS

💡 Regras de ouro pra evitar conflitos
Situação	             Regra
Antes de começar o dia	     git pull origin develop
Antes de criar uma feature   Sempre crie a partir da develop
Durante o trabalho	     Commits pequenos e frequentes
Antes de fazer merge	     git pull origin develop (garante estar atualizado)
Após o merge	             git push origin develop
Se houver conflito	     Resolva localmente com calma no VS Code, depois git add . && git commit -m "Resolve conflito"
Depois de concluir	     Delete a feature (limpa o histórico)

⚠️ Dicas ninjas — Evitar sobrescritas
- Se vocês estiverem mexendo no mesmo módulo (ex: usuarios/views.py), antes de iniciar:
- Converse rapidamente (“estou alterando o módulo de usuários agora”).
- Dê git pull antes de começar.
- Faça commits pequenos.
- Evite --force push a não ser em casos realmente controlados.


# 🧠 CONCLUSÃO

Você e o outro dev devem trabalhar sempre em branches isoladas (feature/), criadas a partir da develop.
 
- A develop é o ponto de integração (teste conjunto)
- A main é o ponto de produção (versões estáveis com tag).