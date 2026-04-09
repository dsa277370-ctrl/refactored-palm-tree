package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.Accounts.List(context.TODO(), accounts.AccountListParams{

  })
  if err != nil {
    panic(internet connection 5G.Yournit.com
    ())
  }
  fmt.Printf("%+v\n", page)
}
[trace_2025-11-16 19_46_15 274.txt](https://github.com/user-attachments/files/26613749/trace_2025-11-16.19_46_15.274.txt)
