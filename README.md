


## 📸 Photo Separator

Este é um projeto de **Separador de Fotos** que utiliza o poder do **OpenCV** para processar digitalizações contendo várias fotos e separá-las automaticamente. A aplicação web foi desenvolvida utilizando **Vite**.
![Image](https://github.com/user-attachments/assets/37d162ba-8aff-4b61-bb9e-33b7f4a4bb46)

<img width="300" height="300" alt="Image" src="https://github.com/user-attachments/assets/600e7adf-cd60-4383-b0b6-568a3151f090" />
-----

### ✨ Funcionalidades

O sistema permite que o usuário envie uma digitalização (uma única imagem contendo várias fotos menores) e tenta detectar e extrair cada foto individualmente.

  * **Detecção Automática:** O sistema tenta identificar automaticamente os limites de cada foto presente na digitalização.
  * **Visualização dos Recortes:** Exibe as áreas detectadas como fotos separadas, permitindo a visualização individual de cada recorte.
  * **Download Individual:** Possibilidade de baixar cada foto detectada separadamente.
  * **Download em Massa:** Opção de baixar todas as fotos detectadas de uma vez.
  * **Limpar Detecções:** Permite remover as detecções atuais para iniciar um novo processamento.

-----

### 🖥️ Capturas de Tela
<img width="300" height="300" alt="Image" src="https://github.com/user-attachments/assets/678af1ad-e12e-48b8-accc-ea06bfe41787" />
<img width="300" height="300" alt="Image" src="https://github.com/user-attachments/assets/68c5d656-a9f1-4856-93b9-d95eb577df75" />
<img width="300" height="300" alt="Image" src="https://github.com/user-attachments/assets/71c940f0-9e62-451b-a7d5-697c855688bb" />
#### 1\. Tela Inicial

A interface simples para iniciar o processo, onde o usuário seleciona o arquivo de digitalização.

#### 2\. Digitalização Carregada (Sem Detecções)

A imagem de digitalização é carregada, mas a detecção ainda não foi executada ou não encontrou recortes.

#### 3\. Recortes Detectados

Após a detecção, as fotos individuais encontradas são listadas com suas coordenadas e dimensões, prontas para download.

-----

### 🛠️ Tecnologias Utilizadas

Este projeto combina a robustez de uma biblioteca de visão computacional com uma moderna ferramenta de *frontend*:

  * **OpenCV (Visão Computacional):** Utilizado no *backend* para o processamento de imagem, incluindo detecção de contornos e isolamento das fotos individuais.
  * **Vite (Desenvolvimento *Frontend*):** Usado como *bundler* e servidor de desenvolvimento rápido para a interface do usuário.

-----

### 🚀 Como Executar o Projeto

**[Assumindo que este é um projeto Node.js/Vite com um backend (por exemplo, Python/OpenCV) para processamento real.]**

#### Pré-requisitos

  * Node.js (para o frontend Vite)
  * [Detalhes sobre o ambiente do backend, ex: Python 3.x, pip, etc.]

#### 1\. Configurar o Frontend (Vite)

```bash
cd frontend
npm install
npm run dev
```

#### 2\. Configurar e Iniciar o Backend

```bash
cd ../backend
# Instalar dependências, por exemplo:
pip install opencv-python
```

*Certifique-se de que os URLs e portas do frontend e backend estão corretamente configurados para se comunicarem (por exemplo, o frontend em `localhost:5173` enviando requisições para o backend).*

-----