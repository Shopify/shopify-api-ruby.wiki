For first steps look for the README.rdoc file. 

Considering you already have the shop `token` and the shop `url` (eg. "yourshopname.myshopify.com") and you activated the session using:

    session = ShopifyAPI::Session.new("yourshopname.myshopify.com", "tokentokentoken")
    session.valid?  # returns true

    ShopifyAPI::Base.activate_session(session)

After this point you can access the store data using `ShopifyAPI::#Class#Method`. The ShopifyAPI is a ActiveResource object, this means that all methods like `find`, `all`, `first`, `count` (and on) are available for use, including the `find` filters.

Here is a list of available calls you can use:

#### Get info about the Shop

    ShopifyAPI::Shop.current

#### Get 10 products 

    ShopifyAPI::Product.find(:all, :params => {:limit => 10})

#### Get last 10 orders

    ShopifyAPI::Order.find(:all, :params => {:limit => 5, :order => "created_at DESC" })

### ScriptTag

More info about ScriptTag [here](http://docs.shopify.com/api/scripttag).

    # Create a new ScriptTag
    ShopifyAPI::ScriptTag.create({:src => "http://your-url.com/script.js", :event => 'onload'})

    # Find ScriptTag by src
    ShopifyAPI::ScriptTag.find(:all, :params => {:src => "http://your-url.com/script.js"})

### Webhook

More info about Webhooks [here](http://docs.shopify.com/api/webhook).

    # Create a Webhook to notify when the app is uninstalled 
    # (look for the documentation for more topics options)
    ShopifyAPI::Webhook.create(:topic => "app/uninstalled", :format  => "json", :address => "http://your-url.com/uninstall")

### One Time Charge

More info about Application Charge [here](http://docs.shopify.com/api/applicationcharge).

It allows you to make/get info about 1 time charges.

    # create a on time charge
    ShopifyAPI::ApplicationCharge.create({:name => "Super Duper Expensive action", :price => 100.0, :return_url => "http://super-duper.shopifyapps.com"})

    # get all application charges
    ShopifyAPI::ApplicationCharge.all

### Recurring Subscription Charge

More info about Recurring Subscription Charge [here](http://docs.shopify.com/api/recurringapplicationcharge).

Allows you to create/fetch recurring subscriptions on a store.

    # create a new subscription
    ShopifyAPI::RecurringApplicationCharge.create({:name => "Basic Plan", :price => 15.0, :trial_days => 7})

    # get all recurring charges (canceled or not)
    ShopifyAPI::RecurringApplicationCharge.all

### Metafields

More info about Metafields [here](http://docs.shopify.com/api/metafield)

    # Get first metafield
    ShopifyAPI::Metafield.first

    # Get first product metafields
    ShopifyAPI::Product.first.metafields

    # Add metafield to product
    metafield = ShopifyAPI::Metafield.new(key: "desired_key", namespace: "your_app_name", value: "The content!", value_type: "string")
    product = ShopifyAPI::Product.first
    product.add_metafield(metafield)