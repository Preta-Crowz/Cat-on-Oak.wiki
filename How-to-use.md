Deno
```ts
class Template(file:string) // file name to load, can be any text file
Template.render:string(data:Object) // render template with data
```

Template
```html
%{filename} <!-- can include other template. -->
${pathOnData} <!-- include data, path can be used if you passed object or array. -->
${load?fallback} <!-- if first data was false or not found, then fallback will displayed. -->
?{condition|true|false} <!-- if condition is true, second one will displayed. if not, third one will displayed. -->
```