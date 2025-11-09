from pathlib import Path

# Conteúdo do README.md
readme_content = """# Posting Page

## Descrição do Projeto
Este projeto tem como objetivo criar uma página web que simula a criação de um post semelhante a redes sociais como Facebook ou LinkedIn.  
O usuário pode digitar um título e um conteúdo e, ao clicar em "Publicar", esses dados são enviados para uma API pública.  
O retorno da API é então exibido na própria página, mostrando o título e o conteúdo publicados.

O projeto foi desenvolvido utilizando **HTML**, **CSS** e **JavaScript puro**, com o uso da **Fetch API** para comunicação com a API externa.

---

## Funcionalidades
- Campo para inserir o título do post.
- Campo para inserir o conteúdo do post.
- Botão para enviar o post.
- Envio de dados para a API via método POST.
- Exibição do resultado retornado da API diretamente na página.

