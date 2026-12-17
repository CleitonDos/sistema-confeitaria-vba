# 🧁 Sistema Confeitaria VBA - Controle de Custos de Produção

Este é um sistema desenvolvido em **Excel com VBA** para apoiar o controle de custos de produção e o registro de dados no dia a dia de uma confeitaria, com formulários e automações integrados às planilhas. Permite cadastrar matérias-primas, embalagens e receitas, e calcula automaticamente o custo de cada produto.

> A planilha contém **dados simulados (fictícios)**: teste todas as funções à vontade, cadastrando, alterando e excluindo ingredientes e preços sem medo de errar.

---

## 🚀 Como executar o projeto

1. Acesse a página do repositório no GitHub, clique no botão verde **Code** e selecione **Download ZIP**.
2. Extraia (**descompacte**) o arquivo `.zip` em uma pasta no seu computador.
3. Clique com o **botão direito** sobre o arquivo **`Custo de Produção.xlsm`**, vá em **Propriedades**, marque a opção **Desbloquear** (na parte inferior da aba *Geral*, se aparecer) e clique em **OK**.
4. Abra o arquivo **`Custo de Produção.xlsm`** no **Microsoft Excel para desktop** (Windows ou Mac).
5. Se aparecer a barra amarela de **"Aviso de Segurança"**, clique em **Habilitar Conteúdo**. Sem isso, os botões e formulários não funcionam.
6. Clique no botão **FORMULÁRIO** para abrir o sistema.

> ⚠️ O sistema não funciona corretamente no Excel da Web (navegador).

| 🔑 Acesso |
|---|
| Não há usuário e senha |

---

## 🖼 Telas do sistema

### Tela inicial

Ao abrir a planilha, o botão **FORMULÁRIO** abre a janela onde o usuário navega por todo o sistema.

![Tela inicial](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/8cc95b847b5cf398868d366b0c14619d03d64dec/tela%20inicial%20ao%20abrir%20formulario.png)

### Relatório de custo de produção

Lista todos os produtos cadastrados com os custos de massa, recheio, gás e embalagem, o rendimento, o custo unitário e o custo total. Dê um **duplo clique** sobre a receita para ver a foto do produto pronto.

![Relatório de custo de produção](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/8cc95b847b5cf398868d366b0c14619d03d64dec/Tela%20Relatorio%20Custo%20de%20Produ%C3%A7%C3%A3o.png)

### Cadastro de matéria-prima

Primeiro ícone. Permite visualizar, incluir, editar e excluir ingredientes (ingrediente, grupo, quantidade, medida e valor), com filtros por nome e por grupo. Os grupos podem ser criados (**+**) ou removidos (**X**). O sistema não deixa apagar itens usados em receitas.

![Cadastro de matéria-prima](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/8cc95b847b5cf398868d366b0c14619d03d64dec/Tela%20Cadastro%20de%20Materia%20Prima.png)

### Cadastro de embalagens

Segundo ícone (caixa). Permite visualizar, incluir, editar e excluir as embalagens, com o valor unitário calculado.

![Cadastro de embalagens](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/8cc95b847b5cf398868d366b0c14619d03d64dec/Tela%20Cadastro%20de%20Embalagem.png)

### Cadastro de receitas

Terceiro ícone (caderno). Cadastro da receita com ingredientes da massa, do recheio e da cobertura, embalagem, tempo de forno, temperatura, vazão e preço do gás. Também permite editar receitas já cadastradas e trocar a imagem do produto.

![Cadastro de receitas](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/8cc95b847b5cf398868d366b0c14619d03d64dec/Tela%20Cadastro%20de%20Receitas.png)

### Impressão de receitas e simulador de produção

Quinto ícone (caderno com lápis). À esquerda, a lista de receitas com a imagem do produto. À direita, o simulador: escolha a receita, informe quantas receitas vai produzir e clique no botão azul para listar os ingredientes e o custo. O botão branco salva a receita em PDF.

![Impressão de receitas e simulador de produção](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/afc981c2623ffc908310ae78079e43a7485979c4/Tela%20impess%C3%A3o%20Receita.png)

**Exemplo de PDF gerado:**

![PDF da receita](https://github.com/CleitonDos/sistema-confeitaria-vba/blob/46539320cdedee275ba5b522aeb9de6cb7ecb351/PDF%20Receita.png)

---

## 🎥 Vídeo: como cadastrar matéria-prima

Assista ao passo a passo do cadastro de matéria-prima: **[clique aqui para ver o vídeo](https://github.com/user-attachments/assets/f33b6b8c-8ff8-4ef6-96de-f1e4bc07fb06)**

---

## 🗂 Funcionalidades do Sistema

O sistema possui as seguintes funcionalidades:

- Cadastro, edição, exclusão e consulta de matérias-primas, com filtros e validação
- Gestão de grupos e categorias de ingredientes
- Cadastro, edição e exclusão de embalagens
- Cadastro de receitas com massa, recheio, cobertura, embalagem, tempo de forno e temperatura
- Relatório de custo de produção com custo de massa, recheio, gás e embalagem
- Simulador de produção, que calcula os ingredientes e o custo para várias receitas
- Exportação da receita em PDF
- Imagem do produto vinculada a cada receita

---

## 🛠 Tecnologias Utilizadas

- Microsoft Excel
- VBA (Visual Basic for Applications)
- UserForms do VBA

---

![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-blue?style=flat)

---

Feito com ❤️ por **Cleiton Reis** · cleiton.dos.rei@gmail.com
