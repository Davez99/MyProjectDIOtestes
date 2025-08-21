

### Cenário de Sucesso: Login com Credenciais Válidas

Este cenário testa o fluxo ideal, onde o usuário insere as informações corretas e consegue acessar sua conta.

**Funcionalidade:** Login de Usuário
**Como:** um usuário da plataforma DIO
**Eu quero:** fazer login
**Para que:** eu possa acessar meu perfil e conteúdos.

**Cenário:** Login bem-sucedido com credenciais válidas

* **Dado** que eu estou na página de login da DIO
* **E** que eu tenho uma conta cadastrada com e-mail "usuario@exemplo.com" e senha "senha123"
* **Quando** eu preencho o campo de e-mail com "usuario@exemplo.com"
* **E** preencho o campo de senha com "senha123"
* **E** clico no botão "Entrar"
* **Então** eu devo ser redirecionado para a página inicial da minha conta
* **E** a mensagem de boas-vindas deve ser exibida no topo da página.

---

### Cenário de Erro: Login com Credenciais Inválidas

Este cenário testa o fluxo de erro, onde o usuário tenta fazer login com informações incorretas.

**Funcionalidade:** Login de Usuário
**Como:** um usuário da plataforma DIO
**Eu quero:** fazer login
**Para que:** eu possa acessar meu perfil e conteúdos.

**Cenário:** Login falho com credenciais inválidas

* **Dado** que eu estou na página de login da DIO
* **Quando** eu preencho o campo de e-mail com "usuario_invalido@exemplo.com"
* **E** preencho o campo de senha com "senha_incorreta"
* **E** clico no botão "Entrar"
* **Então** uma mensagem de erro "E-mail ou senha incorretos" deve ser exibida
* **E** eu devo permanecer na página de login.