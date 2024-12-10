Let Start to enjoy ParsBank Gem.

# Ruby On Rails

1. Add ParsBank gem to your Gemfile:

`gem 'parsbank'`

> in ParsBank gem we work on easy integration with difference rails versions so don't need add gem version

2. Create config file inside `config/initializers` on rails application(for explain full arguments of configurations see [Configuration-Files](https://github.com/abrfanet/parsbank/wiki/Configuration-Files) page)

```ruby
ParsBank.configuration do |config|
    config.callback_url = 'YOUR CALLBACK LOCATION FROM BANK Gateway https://example.com/CallBack'
    config.secrets_path = Rails.root.join('config/bank_secrets.yaml') #PATH OF YOUR BANKS CREDITS like merchant id, username, password or token
    # Model for store transactions
    # Transaction model should have amount, status, bank_name, callback_url, authority_code or anything you need
    config.model = Transaction 
end
```

3. Put your bank credential in `config/bank_secrets.yaml` 

```yaml
mellat:
  enabled: true
  username: REPLACE_MELLAT_USERNAME
  password: REPLACE_MELLAT_PASSWORD
  terminal_id: REPLACE_MELLAT_TERMINAL_ID
  min_amount: 10000
  callback_url: https://Your-Site.com/callback # Optional When Already Added to config/initializers
zarinpal:
   token: REPLACE_ZARINPAL_TOKEN
   min_amount: 10000
saman:
   terminal_id: REPLACE_TERMINAL_ID
   min_amount: 10000
zibal:
   token: REPLACE_ZIBAL_TOKEN
   min_amount: 10000
```

4. In your checkout page view use ParsBank.list_payment_gateways
```erb
<ul>
    <% ParsBank.list_payment_gateways.each do |lpg| %>
       <li>
         <input type="radio" name="selected_bank" value="<%= lpg.name %>">
         <label for="<%= lpg.name %>"><%= lpg.name %></label>
       </li>
    <% end %>
</ul>

```

5. Redirect user on checkout submit action

```rails
def checkout
...Your Code...
redirect_to html: ParsBank.redirect_to_gateway(amount: 200000, bank: 'saman')
end
```

> You can use random bank name with 'random' key, every available bank in your secrets selected with priority of Health Check banks

6. User Callbacks

```rails
def callback
...Your Code...
ParsBank.can_verify(params)
...Your Code...
end
``` 
```can_verify``` function return an object of status payment

**✅ Success Example:**
```ruby
{id: 1234, status_message: :ok, status: 200, bank_status: 200, bank_name: 'resalat'}
```
**❌ Failed Example:**
```ruby
{id: 1234, status_message: :nok, status: 401, bank_status: 50, bank_name: 'resalat'}
```

