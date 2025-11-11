## ProjetoDesktopJS

-----

### Comando para criar e ativar o ambiente virtual
```
python.exe -m venv .venv

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

.\.venv\Scripts\activate
```


---

## **Tutorial: Criando um App Desktop com JavaScript (Electron.js)**

---

### **1. Pré-requisitos**

Antes de começar, instale:

* [Node.js](https://nodejs.org) (versão LTS recomendada)
* Um editor de código (ex: **VS Code**)
* Git (opcional, mas útil)

Para confirmar se o Node está instalado:

```bash
node -v
npm -v
```

---

### **2. Crie o projeto**

Abra o terminal e digite:

```bash
mkdir bloco-notas
cd bloco-notas
npm init -y
```

Isso cria uma pasta com um projeto Node básico.

---

### **3. Instale o Electron**

```bash
npm install electron --save-dev
```

---

### **4. Estrutura de arquivos**

Crie esses arquivos dentro da pasta `bloco-notas`:

```
bloco-notas/
│
├── package.json
├── main.js
└── index.html
```

---

### **5. Edite o `package.json`**

Abra o arquivo `package.json` e adicione esta linha **logo após `"main": "main.js",`**:

```json
{
  "name": "bloco-notas",
  "version": "1.0.0",
  "description": "Bloco de notas simples com Electron.js",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "devDependencies": {
    "electron": "^32.0.0"
  }
}
```

---

### **6. Crie o arquivo `main.js`**

Esse é o código principal do app (processo principal do Electron):

```js
const { app, BrowserWindow } = require("electron");
const path = require("path");

function createWindow() {
  const win = new BrowserWindow({
    width: 600,
    height: 400,
    webPreferences: {
      nodeIntegration: true,
      contextIsolation: false,
    },
  });

  win.loadFile("index.html");
}

app.whenReady().then(createWindow);
```

---

### **7. Crie o arquivo `index.html`**

Esse é o visual do seu aplicativo (interface):

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Bloco de Notas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 10px;
      background-color: #f3f3f3;
    }
    textarea {
      width: 100%;
      height: 300px;
      font-size: 16px;
      padding: 10px;
      resize: none;
    }
    button {
      margin-top: 10px;
      padding: 10px 20px;
      font-size: 16px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h2>📝 Bloco de Notas</h2>
  <textarea id="texto"></textarea><br>
  <button onclick="salvar()">💾 Salvar</button>

  <script>
    const fs = require("fs");
    const path = require("path");

    function salvar() {
      const texto = document.getElementById("texto").value;
      const caminho = path.join(__dirname, "anotacao.txt");
      fs.writeFileSync(caminho, texto, "utf8");
      alert("Arquivo salvo em: " + caminho);
    }
  </script>
</body>
</html>
```

---

### **8. Execute o aplicativo**

No terminal, dentro da pasta do projeto, digite:

```bash
npm start
```

O aplicativo abrirá em uma janela, permitindo digitar e salvar o conteúdo em um arquivo `anotacao.txt` dentro da mesma pasta.

---


