## Prerequisites

1. If you don't already have one, create a [Wallee](https://wallee.com/) account and set up a space.
2. Create an application user that is allowed to access the space you want to link to the Shopware store.
3. Setup at least one each of processor, payment method and connector configuration.

## Installation

![Plugin Manager](images/plugin-manager.png)

1. Upload the plugin files to the store's root directory using FTP/SSH.
2. Login to the backend of your Shopware store.
3. Start the store's Plugin Manager (**Configuration -> Plugin Manager**) and open the part **Installed**.
4. Click the plugin's **Install** button to install it.
5. Activate the plugin.

## Configuration

![Plugin Configuration](images/plugin-configuration.png)

1. The plugin's configuration can be found in the Plugin Manager or in the **Payment methods** folder in **Configuration -> Basic settings**.
2. Enter the Wallee application user's access information and the space id.
3. Save the values by clicking the **Save** button.
4. Click the **Synchronize** button to create the payment methods in the Shopware store and setup the necessary webhooks.
5. Be aware that you **link the payment method to the shipping method** otherwise it can not be used in the checkout.  

### Payment Method Configuration

The configuration of the payment methods is done in Wallee. After following the steps of the basic configuration, the Wallee payment method configurations will be automatically synchronized into the Shopware store.