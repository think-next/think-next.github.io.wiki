you can create a directory "/data" to restore your config data. for example 

create directory in main path
```
mkdir data
```

first, we use .toml format to explain. touch a file `home_navigator.toml`， then edit it
```
touch home_navigator.toml
```

create a slice struct navigator, the element is map include the fields title、href. the content is shown above:
```
# navigator bar
[[navigator]]
    title = "我的博客"
    href = "/index"
[[navigator]]
    title = "向大神学习"
    href = "/index"
[[navigator]]
    title = "刻意联系"
    href = "/index"
[[navigator]]
    title = "今日计划"
    href = "/index
``` 

we can use it through function `range`, for example:
```
{{ range .Site.Data.home_navigator.navigator }}
    <a class="py-2 d-none d-md-inline-block" href="">{{ .title }}</a>
{{ end }}

```