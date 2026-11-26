# Passo a passo para executar a calculadora

Este guia registra os ajustes feitos para abrir a calculadora no navegador.

## 1. Abrir a pasta correta no terminal

No terminal do VS Code, entre na pasta do projeto:

```powershell
cd "C:\Users\HENRIQUE\Desktop\projeto yung\calculadora"
```

## 2. Instalar o React

O projeto usava React, mas as dependências `react` e `react-dom` não estavam instaladas. Instale-as com:

```powershell
npm install react react-dom
```

## 3. Ajustar a extensão do componente

O arquivo da calculadora contém JSX. Por isso, seu nome precisa terminar em `.jsx`, não `.js`:

- Renomeie `src/components/calculator.js` para `src/components/calculator.jsx`.
- Em `src/App.jsx`, use este import:

```jsx
import { Calculator } from "./components/calculator.jsx";
```

## 4. Fazer o ponto de montagem do React coincidir

O HTML tem um elemento com `id="app"` em `index.html`. Em `src/main.jsx`, o React precisa procurar esse mesmo ID:

```jsx
createRoot(document.getElementById('app')).render(
```

Os IDs precisam ser iguais para que o React consiga mostrar a aplicação na página.

## 5. Configurar o Tailwind CSS no Vite

Os elementos apareciam, mas sem estilo porque o Vite precisava carregar o plugin do Tailwind. Crie `vite.config.js` dentro da pasta `calculadora` com:

```js
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [tailwindcss()],
})
```

## 6. Iniciar e abrir a calculadora

Se o servidor já estiver rodando, pare-o com `Ctrl+C`. Depois execute:

```powershell
npm run dev
```

Abra no navegador o endereço mostrado no terminal, normalmente `http://localhost:5173/`.

## Se a página continuar em branco

Abra as ferramentas do navegador com `F12`, selecione a aba **Console** e verifique a mensagem de erro. Também confira se o terminal onde o Vite está rodando mostra algum erro.
