We tested on adJ/OpenBSD 7.6 on amd64.

# With next.js 15.2.4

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

# With vite 6.2.0

```sh
% npm create vite@latest minvt4 -- --template react
% cd minvt4
```
Editing `package.json` to add:
```json
  "overrides": {
    "rollup": "npm:@rollup/wasm-node"
  }
```
Then starting the development server with
```sh
% npm install
% npm run dev
```
And opening in a browser <http://localhost:5173/> will work:

![image](https://github.com/user-attachments/assets/5df1d746-3b1e-4db7-9e67-4fcbcc1ca165)

After we stop the server and add `tailwindcss` by following the instructions of <https://tailwindcss.com/docs/installation/using-vite>

```sh
% npm install tailwindcss @tailwindcss/vite
```

Then we edit `vite.config.js` to make it:
```js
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

Then we add at the beginning  of `src/index.css`:

```css
@import "tailwindcss";
```

And finally running with `` and trying to open http://localhost:
```sh
% npm run dev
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

We leave a working example at: https://github.com/vtamara/minvt4/

We reported the problem at https://github.com/tailwindlabs/tailwindcss/issues/17452


## Workaround by downgrading to tailwindcss v3

```sh
% npm remove @tailwindcss/vite tailwindcss
```

And then following <https://v3.tailwindcss.com/docs/guides/vite>

```sh
% npm install -D tailwindcss@3 postcss autoprefixer
% npx tailwindcss init -p
```
Removing the lines added to `vite.config.js`

Editing `tailwind.config.js` to make it:
```js
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Changing the line added to `src/index.css` for:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Will make possible to run the project.  But to include some tailwindcss add to `src/App.jsx` something like:
```jsx
<h1 className="text-3xl font-bold underline">
   Hello world!
</h1>
```

We leave a working example in the branch `t3`  of the repository we used to report the problem: https://github.com/vtamara/minvt4/tree/t3