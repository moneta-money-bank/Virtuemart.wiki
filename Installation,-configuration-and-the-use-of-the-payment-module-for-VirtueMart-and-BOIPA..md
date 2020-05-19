
## Introduction

This manual is for the installation, configuration and the use of the payment module for VirtueMmart and BOIPA.

**System requirements:**

- Joomla version 3.8.3+, refer to [https://docs.joomla.org/J3.x:Installing\_Joomla](https://docs.joomla.org/J3.x:Installing_Joomla)
- PHP 7.0 +, refer to [https://www.php.net/downloads.php](https://www.php.net/downloads.php)
- VirtueMart version 3.2.6 +, refer to [https://virtuemart.net/downloads](https://virtuemart.net/downloads)
- BOIPA Merchant ID / password
- BOIPA payment plugin distribution.

**Before we dive into installation part, we have the below assumptions:**

- You have installed Joomla and VirtueMart properly
- You have Joomla administrator login details
- Your VirtueMart website MUST be accessible on internet with below URL format:

[http://www.your\_ecommerce\_domain.com/anything](http://www.your_ecommerce_domain.com/anything) or http://your\_public\_ip:port/anything

The following are not supported by the plugin:

http://localhost:anyport/anything or [http://127.0.0.1/anything](http://127.0.0.1/anything)

_There's a server-to-server transmission between IPG gateway and the VirtueMart website__._ _When transaction completes on IPG gateway, the gateway will notify merchant's VirtueMart website asynchronously via HTTP post. If the website is not visible to IPG gateway, the HTTP post will fail. This results in the payment data in VirtueMart inconsistent._

**Notes** :

- We recommend before getting started you take a full backup of your website.
- Installation &amp; screenshots are based on VirtueMart 3.2.6 and Joomla 3.8.3 version

## Installation & Configuration

1. Install the plugin (BOIPA.zip) like any Joomla extension by going to Extensions \> Manage \> Install

 ![](https://github.com/learyeoin/media/blob/master/VirtueInstall1.png)

2. Once installed you should see the message:

![](https://github.com/learyeoin/media/blob/master/VirtueInstallSuccess.png)

3. Next go to Components > VirtueMmart > Payment Methods (also located under the shop accordion on the left-hand side menu within VirtueMmart)

![](https://github.com/learyeoin/media/blob/master/components.png)

4. Click the 'New' button and you will see the screen below. On this screen give your payment any name that is relevant to your customer e.g. "Credit Card Payment". Set Published to Yes, select your currency and ensure that the payment method "BOIPA" is selected, then click the green button 'Save' button.

![](https://github.com/learyeoin/media/blob/master/VirtueBoipaNew.PNG)

5. Once the page reloads you will see the following form fields which must be populated. Please enter them with below values and click 'Save' button. All fields are required.

-  BOIPA Merchant ID: (replace with your merchant ID, should be 3 digits e.g. 666)
-  BOIPA API password: (replace with your API password, should be 4 digits e.g. 1234)
-  BOIPA Payment Brand ID: (replace with your brand ID, should be 1 digit e.g. 1)
- Sandbox should be set to Yes when testing and No when putting live
![](https://github.com/learyeoin/media/blob/master/VirtueBOIPAConfig.PNG)
It is now installed, and you can begin testing. 

![](RackMultipart20200518-4-xdaxee_html_dbcaaed29c20a82a.png)

![](RackMultipart20200518-4-xdaxee_html_c8676c993c013da0.png)

## Refund

To carry out a refund is simple.

1. Just go to the VirtueMmart > Orders screen:

![](https://github.com/learyeoin/media/blob/master/VirtueRefund.png)

2. On the orders screen change the status of the order you wish to refund to refunded as you can see here:

![](https://github.com/learyeoin/media/blob/master/VirtueStatus.png)

3. Once this is changed to refunded go to the top left of the screen and click on the button 'Update Order Status' and the order will be refunded.

![](https://github.com/learyeoin/media/blob/master/VirtueRefund2.png)

4. This can be verified in the merchant payments back office.

## Test & Live Credentials

- **Sandbox** should be set to Yes when testing and No when putting live
- **BOIPA Merchant ID:** (replace with your merchant ID, should be 3 digits e.g. 666)
- **BOIPA API password:** (replace with your API password, should be 4 digits e.g. 1234)
- **BOIPA Brand ID:** (replace with your brand ID, should be 1 digit e.g. 1)
- **Merchant Country?** 
- **Payment Mode?** Redirect, iFrame or HostedPayPage.
- **VMPAYMENT_BOIPA_TRANSACTION_TYPE?** Can choose between Auth & Capture or just Auth
- **Order Status for Pending transactions:** Pending
- **Order Status for Successful transactions:** Confirmed
- **Order Status for Failed transactions:** Cancelled
- **Order status for Refunded transactions:** Refunded
- **Tax:** Optional
- **Debug?** Should be set to No
## Security

1.## Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:

- It's more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
- Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.

2.## What if I don't want to set up SSL/TLS yet?

- You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
- To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.
- Testing

IPG will provide you with an easy test setup before going live.



