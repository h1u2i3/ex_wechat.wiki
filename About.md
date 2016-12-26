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

1. Use ConCache to save temp temporary data，like `access_token`

2. All api method is define in `.exs` file
