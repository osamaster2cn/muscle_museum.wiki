# 配列
### 配列の生成
```
array = [1, 2, 3] 
```

### 連想配列
```
books = {
  "Python入門" => 800,
  "Ruby入門" => 700,
  "C++入門" => 600
}
```

#### イテレータ
```
books.each do |key, val|
  puts "#{key},#{val}円"
end
```