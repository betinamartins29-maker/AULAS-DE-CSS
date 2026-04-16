Vou usar 1x
------------------------------------------
GIT INIT - Iniciar o git, vai acompanhar o rep. local (Pasta).
GIT CONFIG --GLOBAL USER.NAME 'Seu nome' - Cadastra o nome do dev.
GIT CONFIG --GLOBAL USER.EMAIL 'Seu e-mail' - Cadastra o e-mail do dev.

GIT REMOTE ADD ORIGIN LINK - Cria um vinculo entre o rep. local (git) com o rep. remoto(Github).

-----------------------------------------
Comandos para verificar status

GIT STATUS - Verifica quem está na staging area.
GIT --LIST -  Verificar a configuração (Nome | e-mail).

-----------------------------------------
Comandos do GIT

GIT ADD . | GIT ADD * | GIT ADD NOME_ARQUIVO.PY - Adiciona o arquivo na area de staging.
GIT COMMMIT -M 'TEXTINHO' - Salvar no rep. local. (Seu pc).
GIT PUSH -U ORIGIN MAIN | MASTER - Enviar o rep. para o github.

-----------------------------------------
>>>>>>>>>>>>>>>>>>>Ordem de comandos<<<<<<<<<<<<<<<<<<<

git init
git add .
git commit -m 'textinho'
git remote add origin link
git push -u master ou main
Para fixar uma mensagem, passe o cursor sobre ela