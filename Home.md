Welcome to the Go-and-Docker-Training wiki!

> package main

> import "context"
> import "github.com/google/go-github/github"
> import "fmt"

> func main() {
> 	fmt.Println("hello world")
> 	client := github.NewClient(nil)
> 	repositories, _, _ := client.Repositories.List(context.Background(), "kiran002", nil)
> 	for i, repo := range repositories {
> 		_, _, _, err := client.Repositories.GetContents(context.Background(), "kiran002", repo.GetName(), "README.md", nil)
> 		if err != nil {
> 			fmt.Printf("%v. %v does not contain a readme.md \n", i+1, repo.GetURL())
> 		} else {
> 			//_, _ := ex.GetContent()
> 			//ls, _, _ := client.Repositories.ListLanguages(context.Background(), "kiran002", repo.GetName())
> 			fmt.Printf("%v. %v, %v \n", i+1, repo.GetURL(), ls)
> 		}
> 	}
> }
