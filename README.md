# Exercicio-De-Permissoes-Linux-
## Descrição Do Problema 
Preciso configurar acesso para dois devs, criar grupos pastas e dois arquivos "config.txt e deploy.sh" config.txt deve ser lido e escrito pelo usuário, grupo e o outros devem somente visualizar, já deploy.sh deve ser executável pelo usuário e pelo grupo e segue a mesma regra do config.txt para os outros.

## Comandos Usados

<pre> ``` 
groupadd projeto
mkdir /opt/app 
touch /opt/app/config.txt /opt/app/deploy.sh 
useradd -m dev1 
useradd -m dev2 
chown :projeto /opt/app/config.txt /opt/app/deploy.sh 
usermod -aG projeto dev1 
usermod -aG projeto dev2 
chmod 664 /opt/app/config.txt 
chmod 774 /opt/app/deploy.sh ``` </pre>



## O Que Aprendi 

Entendi sobre criação de uma estrutura desde o grupo até o arquivo, entendi que dentro dos grupos de permissões existem donos e que estes podem ser mudados com chown, que chmod edita o que pode ser feito e que cada usuário precisa ser adicionado a grupos para que possa interferir a respeito de arquivos respeitando sua respectiva permissão 
