```sql
Banco de dados (MySQL)

Um schema, museu_treze_de_maio, com duas tabelas: USUARIO e NOTICIA.
Relação 1:N: um usuário pode escrever várias notícias. A chave estrangeira usa ON DELETE RESTRICT, então não é possível apagar um autor que tenha notícias.
Os códigos numéricos são validados por CHECK no banco e mapeados em enums Java: perfil (1 a 3), categoria (1 a 4) e situação (1 a 3).
As senhas são guardadas como hash PBKDF2, nunca em texto puro.
A aplicação acessa o banco por JDBC, com as classes Conexao, UsuarioDAO e NoticiaDAO. As credenciais ficam em config.properties, fora do Git.
Pontos para comentar: o campo "destaque" existe na tela, mas não é salvo no banco.

Parte visual (FXML)

Os arquivos .fxml ficam em src/main/resources e descrevem o layout em XML. O código Java não monta a tela; ele só carrega o layout.
Cada elemento com fx:id é ligado a um campo @FXML do controller, e cada onAction="#metodo" liga um botão a um método.
Telas principais: LoginView, FeedView (lista, busca, filtro por categoria e painel de detalhe), FormNoticiaView (formulário com contadores, tabela de gestão e exclusão com confirmação), PerfilView e UsuariosView.
Os controllers são LoginController, FeedController, FormNoticiaController, PerfilController e UsuariosController. Eles usam o FXMLLoader para trocar de tela.
O menu muda conforme o perfil: o botão "Usuários" só aparece para o administrador, e o "Gerenciar Notícias" para editor e administrador.
```
