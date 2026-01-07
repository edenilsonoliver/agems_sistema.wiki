# 1. Parar e remover apenas Containers e Redes (Padrão)
Este é o comando mais comum. Ele para a execução e apaga os containers, mas mantém seus dados (banco de dados) e as imagens construídas.

powershell

docker-compose down

# 2. Parar e remover Containers, Redes e Volumes (Dados)
⚠️ Atenção: Isso apaga o banco de dados permanentemente. Use se quiser recomeçar do zero.

powershell

docker-compose down -v

# 3. Parar e remover TUDO (Containers, Redes, Volumes e Imagens)
Este é o verdadeiro "oposto" do docker-compose up --build. Ele apaga tudo que foi criado, incluindo a imagem Docker do seu projeto.

powershell

docker-compose down -v --rmi all
(-v apaga os volumes/dados, --rmi all apaga as imagens criadas)