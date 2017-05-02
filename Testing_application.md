The testing application (`debits.debits_test`) also serves as a "template" explaining what structure real applications should have.

The testing application "sells" "Item 1", "Item 2", and "Item 3" payment plans each having a different price.

When the user upgrades to a higher payment plan, the due payment date is adjusted to match the difference of paid price. For example, if the due payment date is 30 days in the future and the price increases 2 times, then the due payment date is adjusted to become 15 days in the future.

When you switch to a lower cost package, the prepaid money are lost. (It is done in this way, because if we would multiply the period to due date two times for price decrease two times, it may become more than 90 days in the future what is not supported by PayPal subscription payments.) Feel free however to make your app to follow any payment logic you want, it is not necessarily should be the same as the logic of `debits_test`.