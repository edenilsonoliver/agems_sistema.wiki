# 1. Parar o servidor Docker atual
powershell
docker-compose down
# 2. Fazer backup da pasta atual (opcional, mas recomendado)
powershell
# Renomear a pasta atual para backup
cd C:\Users\SAMSUNG\Documents
Rename-Item -Path "agems_sistema" -NewName "agems_sistema_backup"
3. Clonar o repositório novamente do Git
powershell
# Se você tem o repositório no GitHub/GitLab
cd C:\Users\SAMSUNG\Documents
git clone <URL_DO_SEU_REPOSITORIO> agems_sistema
OU, se você já tem um repositório Git local:

powershell
cd C:\Users\SAMSUNG\Documents\agems_sistema
# Descartar TODAS as mudanças locais e voltar ao último commit
git reset --hard HEAD
# Puxar a última versão do repositório remoto
git pull origin main
4. Restaurar o arquivo .env (ele não está no Git)
powershell
# Copiar o .env do backup
Copy-Item C:\Users\SAMSUNG\Documents\agems_sistema_backup\.env C:\Users\SAMSUNG\Documents\agems_sistema\.env
5. Subir a aplicação novamente
powershell
cd C:\Users\SAMSUNG\Documents\agems_sistema
docker-compose up -d --build
