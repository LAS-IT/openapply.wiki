Here is an example of caching the OAuth token in a Rail application

```ruby
class Client < Openapply::Client
  def api_key
    Rails.cache.fetch("oa_token", expires_in: 15.days) do
      authentificate.token
    end
  end
end
```