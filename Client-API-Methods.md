This is a list of all available methods for the Volabit API. Be sure to check the official [API documentation](https://coincovemx.github.io/) for more details.

## General Methods

These API calls can be used by anyone with developer credentials.

### [Exchange Rates](https://github.com/coincovemx/api-client/blob/master/lib/volabit/api/rates.rb)

- **spot_prices**: Gets the exchange price from certain currency amount to another currency.
- **tickers**: Gets the exchange price list for the supported currencies.

### [Users](https://github.com/coincovemx/api-client/blob/master/lib/volabit/api/users.rb)

- **me**: Gets account information from the user that authorized the app.
- **user_data**: Alias for `me`.

### [Slips](https://github.com/coincovemx/api-client/blob/master/lib/volabit/api/slips.rb)

- **new_slip**: Creates a slip to load a wallet.
- **create_slip**: Alias for `new_slip`.
- **get_slip_data**: Gets the information of a specific slip.
- **slip_data**: Alias for `get_slip_data`.
- **report_receipt**: Informs of a receipt used to load a wallet's slip.
- **delete_slip**: Deletes a specific slip.
- **get_load_methods**: Gets the options available for loading a slip.
- **load_methods**: Alias for `get_load_methods`.

### [Transactions](https://github.com/coincovemx/api-client/blob/master/lib/volabit/api/transactions.rb)

- **buy_bitcoins**: Instantly buy Bitcoins using fiat balance.
- **sell_bitcoins**: Instantly sell Bitcoins to get fiat balance.
- **send_money**: Instantly send fiat or Bitcoin balance to an address.
- **send_funds**: Alias for `send_money`.
- **new_payment**: Requests a special address to receive a Bitcoin payment that will be instantly converted to the designated currency.

## Merchant Methods

These API calls require developer and _merchant_ credentials.

## Partner Methods

These API calls require developer and _partner_ credentials.

- **[create_user](https://github.com/coincovemx/api-client/blob/master/lib/volabit/api/users.rb#L6)**: Creates a new user account.
- **new_user**: Alias for `create_user`.