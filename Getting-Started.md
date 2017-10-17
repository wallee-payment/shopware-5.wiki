## Prerequisites

1. If you don't already have one, create a [wallee](https://wallee.com/) account, set up a space and sign up for a Shopware account.
2. Then you need to create an application user that is allowed to access the space you want to link to the Shopware store. Navigate to your wallee account > application user and create your application user. The user ID and the authentication key will be shown to you. Make sure to write this information down.
3. Make sure that you grant the application users the necessary rights (Account Admin) in order to configure the webhooks, payment methods etc. out of your WooCommerce store.
4. Setup at least one processor, one payment method and a connector configuration. More information about the processor concept can be found in the [documentation](https://app-wallee.com/doc/payment/processor-concept).

## Installation

![Plugin Manager](images/plugin-manager.png)

1. Upload the extension files to your store’s root directory using FTP/SSH or you simply install the plugin directly from the Shopware plugin store.
2. Login to the backend of your Shopware store.
3. Start the store's Plugin Manager (**Configuration -> Plugin Manager**) and open the part **Installed**. Click the plugin's **Install** button to install it. The plugin is getting activated.

## Configuration

![Plugin Configuration](images/plugin-configuration.png)

1. The plugin's configuration can be found in the Shopware Plugin Manager or in the **Payment methods** folder in **Configuration -> Basic settings**.
2. Enter the credentials from before which means the wallee application user's access information and the space id. The configuration will be done automatically.
3. Save the values by clicking the **Save** button.
4. Click the **Synchronize** button to create the payment methods in the Shopware store and setup the necessary webhooks.
5. Be aware that you **link the payment method to the shipping method** otherwise it can not be used in the checkout.  

### Payment Method Configuration

The configuration of the payment methods is done in wallee. After following the steps of the basic configuration, the wallee payment method configuration will be synchronized automatically into the Shopware store.