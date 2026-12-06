# Histórias de usuário do MVP

## US-01 Cadastrar-se
Como visitante, quero criar uma conta para guardar e acessar minhas finanças com segurança.

**** 

**Critérios de aceite**

- [ ] Informo nome, e-mail e senha e a conta é criada
- [ ] E-mail já cadastrado é recusado com mensagem clara
- [ ] E-mail em formato inválido é recusado
- [ ] Senha com menos de 8 caracteres é recusada
- [ ] Campo obrigatório vazio informa qual campo falta
- [ ] A senha não é exibida e nem guardada em texto puro


## US-02 Fazer login
Como usuário cadastrado, quero entrar na minha conta para acessar minhas finanças com segurança.

**Critérios de aceite**
- [ ] Com e-mail e senha corretos, entro na minha conta e vejo o dashboard
- [ ] Com e-mail ou senha incorretos, vejo a mensagem "Credenciais inválidas", sem indicar qual dos dois errou
- [ ] E-mail ou senha em branco informam qual campo falta
- [ ] Sem estar logado, não consigo abrir as telas de finanças