Welcome to the tri wiki!

**fmt.Printf("%#v\n", items)**

```
func addRun(cmd *cobra.Command, args []string) {
	items := []todo.Item{}
	for _, x := range args {
		items = append(items, todo.Item{Text: x})
	}

	fmt.Printf("%#v\n", items)
}
```

Run and result
```
$ go run main.go add one  345 hello
[]todo.Item{todo.Item{Text:"one"}, todo.Item{Text:"345"}, todo.Item{Text:"hello"}}
```

**fmt.Printf("%v\n", items)**

```
$ go run main.go add one  345 hello
[{one} {345} {hello}]
```