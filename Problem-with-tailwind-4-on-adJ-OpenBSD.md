
# With next.j

We created a minimal next.js project (called `minpc` in this example) with:

 npx create-next-app@latest

And the default configuration

![image](https://github.com/user-attachments/assets/15542799-33c3-43b8-9c1e-f5bcab30cd7d)


That configuration uses tailwindcss with postcss.  
It is possibl to start a development server with 
```sh
cd minpc
yarn dev
```
But trying to browser to localhost:3000 will produce in the terminal:

```
 ○ Compiling / ...                                                             
 ⨯ app/layout.tsx                                                              
An error occurred in `next/font`.                                              
                                                                               
Error: Unsupported OS: openbsd, architecture: x64                              
    at Object.<anonymous> (/home/vtamara/comp/tailwindcss/minpc/node_modules/@tailwindcss/oxide/index.js:303:11)
    at Module._compile (node:internal/modules/cjs/loader:1469:14)                                                     
```

And in the browser:

![image](https://github.com/user-attachments/assets/dca8ec09-a8ac-4fc5-a19d-ba07f4b2aa2a)


Tryin to go back to version 3 of tailwind with:

yarn remove @tailwindcss/postcss
yarn add postcss
yarn add tailwindcss@^3

Anyway fails with:

```
An error occurred in `next/font`.

Error: Cannot find module '@tailwindcss/postcss'
Require stack:
- /home/vtamara/comp/tailwindcss/minpc/node_modules/next/dist/build/webpack/config/blocks/css/plugins.js
- /home/vtamara/comp/tailwindcss/minpc/node_modules/next/dist/build/webpack/config/blocks/css/index.js
- /home/vtamara/comp/tailwindcss/minpc/node_modules/next/dist/build/webpack/config/index.js
- /home/vtamara/comp/tailwindcss/minpc/node_modules/next/dist/build/webpack-config.js
```


We would have to start a next.js project withouth tailwind and after adding postcss and tailwind 3.

----

# With vite

```
npm create vite@latest minvt4 -- --template react
cd minvt4
```
Editing `package.json` to add:
```json
  "overrides": {
    "rollup": "npm:@rollup/wasm-node"
  }
```
And then starting the development server with
```
npm install
npm run dev
```
And opening in a browser http://localhost:5173/ will work:

![image](https://github.com/user-attachments/assets/5df1d746-3b1e-4db7-9e67-4fcbcc1ca165)

After we stop de server and add tailwindcss by following the instructions of https://tailwindcss.com/docs/installation/using-vite

```
npm install tailwindcss @tailwindcss/vite
```

The we edit `vite.config.js` so it becomes:
```
import { defineConfig } from 'vite'                                                                                                                             
import react from '@vitejs/plugin-react'                                                                                                                        
import tailwindcss from '@tailwindcss/vite'                                                                                                                     
                                                                                                                                                                
export default defineConfig({                                                                                                                                   
  plugins: [                                                                                                                                                    
    react(),                                                                                                                                                    
    tailwindcss(),                                                                                                                                              
  ],                                                                                                                                                            
})       
```

Adding at the beginning  of `src/index.css`:

```
@import "tailwindcss";
```

And running:
```
npm run dev
```

will produce the error:
```
failed to load config from /home/vtamara/comp/tailwindcss/minv/vite.config.js
error when starting dev server:
Error: Unsupported OS: openbsd, architecture: x64
    at Object.<anonymous> (/home/vtamara/comp/tailwindcss/minv/node_modules/@tailwindcss/oxide/index.js:303:11)
    at Module._compile (node:internal/modules/cjs/loader:1469:14)
    at Module._extensions..js (node:internal/modules/cjs/loader:1548:10)
...
```
