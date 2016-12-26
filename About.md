Elixir/Phoenix wechat api wraper, ([documentation](http://hexdocs.pm/ex_wechat/)).

## Installation

1. Add `ex_wechat` to your list of dependencies in `mix.exs`:

    ```elixir
    def deps do
      [{:ex_wechat, "~> 0.1.5"}]
    end
    ```

2. Ensure `ex_wechat` is started before your application:

  ```elixir
  def application do
    [applications: [:ex_wechat]]
  end
  ```

## Feature

1. Use [con_cache](https://github.com/sasa1977/con_cache) to save temp temporary data，like `access_token` ...

2. All api methods are define in `.exs` files.
