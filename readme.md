meu site


nome: flavyo ferreira de oliveira

uc: PUBLICAR APLICAÇÕES WEB

1. Criar um Repositório
Acesse github.com e clique em New repository.
Dê um nome ao repositório, como meu-site.
Marque a opção Public.
Clique em Create repository.
2. Adicionar os Arquivos do Site
Você pode enviar os arquivos de duas formas:

Via navegador: Clique em "Add file" > "Upload files" e envie seus arquivos HTML, CSS, etc.
Via Git (linha de comando):



Shell
git clone https://github.com/seu-usuario/meu-site.git
cd meu-site
# Adicione os arquivos do site
git add .
git commit -m "Primeira versão do site"
git push origin main
3. Ativar o GitHub Pages
Acesse o repositório no GitHub.
Vá em Settings > Pages (menu lateral).
Em Source, selecione a branch main e a pasta / (root) ou docs/, dependendo de onde estão seus arquivos.
Clique em Save.
