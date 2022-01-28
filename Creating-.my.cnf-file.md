## Using the VIM editor

### Steps

1. Create the configuration file using `vi ~/.my.cnf`
2. Enter insert mode by pressing the key `I` and input the following content:<br>
`[mysql]`<br>
`user=root`<br>
`password=mypassword`<br>
`host=myprivateIPaddress`<br>
3. The file can be saved by pressing Esc, typing a colon *:*, typing *wq*, and clicking enter. The file will be saved and you will be returned to the terminal.
4. From terminal, run `chmod 600 ~/.my.cnf` to secure your file.

[Tutorial for using Vim](https://youtu.be/r6euRUb18ks)

[Linux Commands Reference](https://www.loggly.com/wp-content/uploads/2015/05/Linux-Cheat-Sheet-Sponsored-By-Loggly.pdf)
