We use [WePay](https://www.wepay.com/) via the [WePay Ruby SDK](https://github.com/wepay/Ruby-SDK).

*Rationale*: it didn't seem like Stripe's Rails integration was very quick to get started with. No other payment processors were considered in much depth (mrdomino decided not to pursue Paypal or Amazon Payments due to them being a pain to use from Rails in the past.) However, if we find ourselves using OmniAuth, [Stripe's OmniAuth support](http://www.munocreative.com/nerd-notes/winvoice) looks good.

They have a [crowdfunding site howto](https://www.wepay.com/developer/overview/build-a-crowdfunding-site).