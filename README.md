# Control Games 🎮

Loja virtual de jogos eletrônicos feita em **PHP** com **MySQL** e **Bootstrap 5**. O site tem duas partes: a **área do cliente**, onde a pessoa vê o catálogo, se cadastra e entra na conta, e o **painel administrativo**, onde o administrador cadastra e gerencia jogos, usuários, formas de pagamento, plataformas e compras.

![Capa](./docs/capa.jpg)

## 🛒 Área do cliente

| Tela | O que tem |
|------|-----------|
| **Home** | Banner de boas-vindas e menu com home, jogos, sobre, login e cadastro |
| **Jogos** | Catálogo em cards, com capa, gênero, plataformas, tamanho e preço, vindo do banco |
| **Sobre** | Apresentação da loja e de quem desenvolveu |
| **Cadastro** | Nome, sobrenome, CPF, data de nascimento, e-mail, senha e foto de perfil |
| **Login** | E-mail e senha; depois de entrar, o cabeçalho mostra a foto do usuário e o botão de sair |

<p>
  <img src="./docs/01-home.jpg" width="49%">
  <img src="./docs/02-jogos.jpg" width="49%">
</p>
<p>
  <img src="./docs/04-cadastro.jpg" width="49%">
  <img src="./docs/05-login.jpg" width="49%">
</p>

## 🛠️ Painel administrativo

Login próprio (`loginadm.php`) e um menu lateral com as áreas de **usuários, jogos, pagamentos, administradores, telefones, plataformas e compras**. Cada área tem uma lista com botões de alterar e excluir (com janela de confirmação) e um formulário de cadastro.

<p>
  <img src="./docs/07-login-adm.jpg" width="49%">
  <img src="./docs/09-admin-jogos.jpg" width="49%">
</p>
<p>
  <img src="./docs/10-admin-cadastrar-jogo.jpg" width="49%">
  <img src="./docs/11-admin-usuarios.jpg" width="49%">
</p>

## 🗂️ Estrutura

![Estrutura do sistema](./docs/estrutura.jpg)

    ├── area-cliente/    # home, jogos, sobre, cadastro, login, editar perfil
    ├── area-admin/      # um módulo por tabela: index.php, register.php e process.php
    ├── model/           # classes (User, Jogo, Adm, Compra...) e conexão PDO
    ├── dao/             # consultas ao banco (insert, select, update, delete)
    ├── componentes/     # cabeçalhos, menu do admin, rodapé e modal
    ├── css/  js/  img/
    └── bdloja.sql       # script do banco

## 🛠️ Tecnologias

- PHP 8 com PDO
- MySQL / MariaDB
- Bootstrap 5, Bootstrap Icons e Font Awesome
- HTML, CSS e JavaScript (jQuery e jQuery Mask)

## ▶️ Como rodar

1. Instale o [XAMPP](https://www.apachefriends.org/) (Apache + MySQL).
2. Copie a pasta do projeto para o `htdocs`.
3. No phpMyAdmin, crie o banco `bdloja` e importe o arquivo `bdloja.sql`.
4. Acesse `http://localhost/Trabalho-pw2/` para a loja e `http://localhost/Trabalho-pw2/loginadm.php` para o painel.

> A conexão usa `root` sem senha (veja `model/Conexao.php`). Os arquivos `dao/UserDao.php`, `dao/JogoDao.php` e `dao/AdmDao.php` carregam a conexão pelo caminho `C:\xampp\htdocs\oi\Trabalho-pw2\`; se a pasta estiver em outro lugar, ajuste esse caminho.

## 💬 Sobre o projeto

A Control Games foi o trabalho de Programação Web 2 que fiz na ETEC: uma loja virtual de jogos com duas partes, uma para o cliente e outra para o administrador.

Do lado do cliente, a pessoa entra no site, vê os banners e acessa o catálogo, em que cada jogo aparece num card com capa, gênero, plataformas, tamanho e preço. Dá para criar uma conta com foto de perfil e, depois de fazer login, o cabeçalho passa a mostrar a foto e o botão de sair. Também tem uma página "Sobre" contando o que é a loja.

Do lado do administrador, tem um login separado e um painel com menu lateral. Por ele dá para cadastrar, alterar e excluir jogos (com a imagem da capa), usuários, formas de pagamento, plataformas, administradores, telefones e compras. Antes de excluir, aparece uma janela perguntando se você tem certeza.

Foi o maior projeto em PHP que eu tinha feito até então, e o que mais aprendi foi organizar o código em camadas. Em vez de colocar SQL no meio das páginas, separei as classes que representam os dados (`model`), as classes que conversam com o banco (`dao`) e as páginas de cada área. Cada módulo do painel segue o mesmo padrão: uma página que lista, uma que mostra o formulário e uma que processa.

### Tecnologias que usei

- **PHP:** a linguagem do back-end. As páginas misturam HTML com PHP, por exemplo para percorrer a lista de jogos com `foreach` e montar um card para cada um.

- **PDO:** a conexão fica na classe `Conexao`, com um método estático `conectar()` que cria o objeto `PDO` com o modo de erro por exceção. As consultas usam `prepare` e `bindValue`, o que protege contra SQL injection.

- **Model e DAO:** na pasta `model` ficam as classes `User`, `Jogo`, `Adm`, `Compra`, `Pagamento`, `Plataforma` e `TelAdm`, com getters e setters. Na pasta `dao` ficam as classes que fazem `insert`, `selectAll`, `selectById`, `update`, `delete` e a checagem de login.

- **Módulos index / register / process:** cada área do painel tem uma página de lista, um formulário que serve tanto para cadastrar quanto para editar, e um `process.php` que recebe o formulário e chama o método certo do DAO.

- **Sessões:** o cliente logado fica em `$_SESSION["authClient"]` e o administrador em `$_SESSION["authAdm"]`. O cabeçalho muda conforme a pessoa está logada ou não, e o logout usa `session_destroy()`.

- **Upload de imagem:** a foto de perfil e a capa dos jogos são enviadas pelo formulário, salvas com um nome único (`md5(time())`) nas pastas `img/user` e `img/jogo`, e o nome do arquivo vai para o banco.

- **MySQL / MariaDB:** o banco `bdloja` tem as tabelas `tbuser`, `tbjogo`, `tbadm`, `teladm`, `tbcompra`, `tbformapagamento`, `tbplataformajogo` e `tbgenerojogo`. Modelei e exportei pelo phpMyAdmin.

- **Bootstrap 5, Bootstrap Icons e Font Awesome:** usei o grid e os cards do Bootstrap no catálogo, as tabelas e os modais no painel e os ícones no menu lateral e nos botões de alterar e excluir.

- **JavaScript e jQuery:** um script abre o modal de confirmação antes de excluir e mostra a prévia da foto escolhida no cadastro. O jQuery Mask está no projeto para as máscaras de campo.
