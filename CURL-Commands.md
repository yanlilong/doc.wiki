### `jq`
example:
`~$ curl https://api.github.com|jq '.current_user_url'`

  `% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current

                                 Dload  Upload   Total   Spent    Left  Speed

`100  2178  100  2178    0     0  18615      0 --:--:-- --:--:-- --:--:-- 18457`

`"https://api.github.com/user"`

jq 是一个解析 JSON并且过滤 属性的工具，
上面的例子列出 JSON 传输的信息，并且过滤出 属性"current_user_url"的值。
如果不显示传输信息，使用 `~$ curl https://api.github.com -s |jq '.current_user_url'`