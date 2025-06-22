**Conexão remota**

[Ajustar conexão remota](https://dba.stackexchange.com/questions/83984/connect-to-postgresql-server-fatal-no-pg-hba-conf-entry-for-host) - [[TOP]] <br>
[Conectando a um banco de dados PostgreSQL pelo pgAdmin](https://brasilcloud.com.br/tutorial/como-acessar-banco-de-dados-postgresql-usando-pgadmin/) <br>

**Passos para liberar conexão remota** <br>

Liberar a [[5432]] no firewall:

- sudo pg_isready  <br>
- sudo su postgres  <br>

- firewall-cmd --permanent --zone=public --add-port=5432/tcp  <br>
- firewall-cmd --permanent --zone=public --add-port=5432/udp  <br>
- firewall-cmd --reload   <br>

Validar se a posta está sendo usada <br>
- netstat -a | grep 5432  <br>

Liberar o serviço do postgres no fireall <br>
- firewall-cmd --add-service=postgresql  <br>

Alterar senha padrão do user postgres <br>

![image](https://github.com/Wanderson304/Postgre/assets/24323230/6444641f-2e68-4219-91c4-c78f006a9962)  <br>

Liberar a rede ou IP que vai acessar o banco <br>

![image](https://github.com/Wanderson304/Postgre/assets/24323230/656f8883-ef4d-4416-8e2f-0aee2a6b3a27) <br>

[[Obs: os dois arquivos estão na pasta cd /var/lib/pgsql/17/data]] <br> 
[[Obs: use libere o acesso para rede 0.0.0.0/0 somente para laboratório]] <br>

[VEJA OS PASSOS AQUI](https://dba.stackexchange.com/questions/83984/connect-to-postgresql-server-fatal-no-pg-hba-conf-entry-for-host) <br>

Reinicie os serviço do postgres <br>

- systemctl restart postgresql <br>

Veja os status do serviço <br>

- systemctl status postgresql <br>

**Se o serviço esta UP então a conexão remota está liberada** <br>


