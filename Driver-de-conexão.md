**Driver de conexão**

Driver OBDC <br>

0 - Habilite o repositório CRB <br>

sudo dnf install -y dnf-plugins-core <br>
sudo dnf config-manager --set-enabled crb <br>

Confirmar se atualizou <br>
dnf repolist | grep crb

0 - Atualize o cache dos repositórios <br>
sudo dnf clean all && sudo dnf makecache <br>

1. Instalar o gerenciador de drivers unixODBC e o driver PostgreSQL <br>

sudo dnf install unixODBC unixODBC-devel postgresql-odbc <br>

Testde de instalação <br>
odbcinst -j

2. Verificar a instalação dos drivers <br>

vim odbcinst -q -d <br>

Para ver a lista de driver abra o arquivo: <br>

etc/odbcinst.ini <br>

Você pode obter mais detalhes sobre o driver com: <br>
Isso mostrará o caminho para os arquivos do driver (Driver e Setup), que serão usados na configuração a seguir.  <br>

odbcinst -q -d -n 'PostgreSQL Unicode' <br>

3. Configurar o arquivo odbc.ini (DSN do usuário/sistema)  <br>

sudo nano /etc/odbc.ini <br>

Adicione as seguintes linhas, substituindo os valores pelos detalhes do seu servidor PostgreSQL:  <br>

[MinhaConexaoPostgreSQL] <br>
Description         = Conexao ODBC para PostgreSQL <br>
Driver              = PostgreSQL Unicode <br>
Trace               = No <br>
TraceFile           = /tmp/sql.log <br>
Database            = seu_banco_de_dados <br>
Servername          = localhost # ou o IP/hostname do servidor <br>
Port                = 5432 <br>
Username            = seu_usuario <br>
Password            = sua_senha <br>
SSLMode             = prefer <br>
FetchBufferSize     = 64000 <br>


Nota: A linha Driver = PostgreSQL Unicode refere-se ao nome do driver listado no passo 2. <br>

4. Testar a conexão ODBC <br>

Use a ferramenta de linha de comando isql (fornecida pelo pacote unixODBC) para testar a conexão com o DSN configurado. <br>

isql -v MinhaConexaoPostgreSQL seu_usuario sua_senha <br>



