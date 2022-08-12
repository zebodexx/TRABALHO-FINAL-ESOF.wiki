Esse projeto foi desenvolvido na arquitetura client-server como apresentado abaixo:

📦Trabalho Final ESOF - Site Inside Sports
┣ 📂css
┃ ┣ 📜styles.css
┣ 📂javascript
┃ ┣ 📜ajaxIndex.js    
┃ ┣ 📜index.js       
┃ ┗ 📜jqueryIndex.js
┣ 📂src
┃ ┣ 📜aboutInsideSports.php           
┃ ┣ 📜confirmRecuperarSenha.php       
┃ ┣ 📜mostraCarrinho.php
┃ ┣ 📜areaCliente.php                 
┃ ┣ 📜contact.php                     
┃ ┣ 📜politicasPrivacidade.php
┃ ┣ 📜buscarProduto.php               
┃ ┣ 📜dadosClientes.php               
┃ ┣ 📜produtoDetalhado.php
┃ ┣ 📜cadastrarUsuario.php            
┃ ┣ 📜deslogarConta.php               
┃ ┣ 📜recuperarSenha.php
┃ ┣ 📜cart.php                        
┃ ┣ 📜editarDadosCliente.php          
┃ ┣ 📜tenisFeminino.php
┃ ┣ 📜clienteAlterarSenha.php         
┃ ┣ 📜editarDadosContatoCliente.php   
┃ ┣ 📜tenisMasculinos.php
┃ ┣ 📜clienteCadNovoEndereco.php      
┃ ┣ 📜editarEndereco.php              
┃ ┣ 📜termosUso.php
┃ ┣ 📜clienteContato.php              
┃ ┣ 📜fechamentoEndereco.php          
┃ ┣ 📜trocasDevloucoes.php
┃ ┣ 📜clienteEndereco.php             
┃ ┣ 📜fechamentoItens.php             
┃ ┣ 📜validarLogin.php
┃ ┣ 📜clienteFavoritos.php            
┃ ┣ 📜fechamentoPagamento.php         
┃ ┣ 📜vestuarioFeminino.php
┃ ┣ 📜clientePedidos.php              
┃ ┣ 📜fechamentoPedido.php            
┃ ┣ 📜vestuarioMasculino.php
┃ ┣ 📜config.php                      
┃ ┣ 📜home.php
┃ ┣ 📜confirmContact.php              
┃ ┗ 📜loginUsuario.php

***

Abaixo (figura 1) é apresentado o diagrama de componentes.

![DIAGRAMA DE COMPONENTES - TRAB FINAL ESOF](https://user-images.githubusercontent.com/88366871/184295303-7f7e2f12-ec5d-4eef-9b31-bfe721b6c99a.png)

figura 1: Diagrama de Componentes

![image](https://user-images.githubusercontent.com/88366871/184303269-863b44a5-5073-462e-a9bb-fae1d6c2617e.png)

figura 1.1: Diagrama de Arquitetura

***

Ao executar a ferramenta [PHPloc](https://github.com/sebastianbergmann/phploc) foi possível obter várias métricas do código-fonte disponíveis abaixo (figura 2). Dentre elas, é possível destacar o número de Linhas de Código (LOC): 7909, sendo que 49 são de comentários, 577 de Linhas Lógicas de Código (LLOC) e as restantes são Linhas de Código Não Comentadas (NCLOC). É possível observar também a Complexidade Ciclomática (por linhas lógicas) em 0.19. 

<img width="837" alt="PRINT PHPLOC" src="https://user-images.githubusercontent.com/88366871/184302141-c86f49b6-fe6d-4344-9e62-0457aa40f698.png">

Figura 2: análise de código-fonte

***

Durante o desenvolvimento do software houve um certo cuidado com alguma propriedade, sendo ela: Integridade Conceitual, cuidando para que haja um padrão de nome de variáveis, métodos e arquivos; Ocultamento de Informação, separando fisicamente os componentes, linguagem clara para os clientes terem facilidade ao usar o site e realizar requisicoes desejadas, tambem foi separado algumas resposabilidades das classes, fazendo com que aumentasse a coesao. O recorte abaixo (figura 3 e 3.1) é um exemplo de código com alta coesão empregado no arquivo "validarLogin.php", responsável requisicao do usuario ao tentar logar na conta, essa classe ira verificar a integridade dos dados, se forem verdadeiras, o usuario esta cadastrado e realiza o login, caso nao sejam, o usuario deve inserir um email e senha validos para realizar o login.

<img width="837" alt="PRINT VALIDAR LOGIN 1" src="https://user-images.githubusercontent.com/88366871/184305282-ce61b289-701e-4bdb-bdc2-5e0249ba42ad.png">
 
Figura 3: Recorte de código

<img width="837" alt="PRINT VALIDAR LOGIN 2" src="https://user-images.githubusercontent.com/88366871/184305341-8f1aece7-6443-4ae1-857a-378c83b564fe.png">

Figura 3.1: Recorte de código

