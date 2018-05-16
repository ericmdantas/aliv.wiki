```js
// npm i --save-dev aliv
const Server = require('aliv')
const aliv = new Server()

app.use((done) => {
   console.log("hey, I'm a sync middleware :)")
   console.log("I run right before a browser reload is about to happen")
   done()
})

app.use((done) => {
   setTimeout(() => {
     console.log("And I'm an async middleware :D")
     console.log("I too run right before a browser reload is about to happen")
     done()
   }, 1000)
})

aliv.start()
```