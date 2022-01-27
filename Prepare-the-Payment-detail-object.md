`var paymentDetails = {` <br>
// Optional, REQUIRED when use online Sandbox environment and account credentials. <br>
`'mp_dev_mode': false,`

// Mandatory String. Values obtained from Razer Merchant Services. <br>
`'mp_username' : 'username',` <br>
`'mp_password' : 'password',` <br>
`'mp_merchant_ID' : 'merchantid',` <br>
`'mp_app_name' : 'appname',` <br>
`'mp_verification_key' : 'vkey123',`  <br>

// Mandatory String. Payment values.  <br>
`'mp_amount' : '1.10',` // Minimum 1.01  <br>
`'mp_order_ID' : 'orderid123',`   <br>
`'mp_currency' : 'MYR',`  <br>
`'mp_country' : 'MY',`  <br>

// Optional, but required payment values. User input will be required when values not passed. <br>
`'mp_channel' : 'multi',` // Use 'multi' for all available channels option. For individual channel selection, please refer to https://github.com/MOLPay/molpay-mobile-xdk-examples/blob/master/channel_list.tsv. <br>
`'mp_bill_description' : 'billdesc',` <br>
`'mp_bill_name' : 'billname',` <br>
`'mp_bill_email' : 'email@domain.com',` <br>
`'mp_bill_mobile' : '+1234567',` <br>

// Optional, allow channel selection.  <br>
`'mp_channel_editing' : false,`

// Optional, allow billing information editing. <br>
`'mp_editing_enabled' : false,` <br>

// Optional, for Escrow. <br>
`'mp_is_escrow': '0',` // Put "1" to enable escrow

// Optional, for credit card BIN restrictions and campaigns. <br>
`'mp_bin_lock' : ['414170', '414171'], `   <br>

// Optional, for mp_bin_lock alert error. <br>
`'mp_bin_lock_err_msg': 'Only UOB allowed',` <br>

// WARNING! FOR TRANSACTION QUERY USE ONLY, DO NOT USE THIS ON PAYMENT PROCESS. <br>
// Optional, provide a valid cash channel transaction id here will display a payment instruction screen. Required if mp_request_type is 'Receipt'. <br>
`'mp_transaction_id': '',` <br>
// Optional, use 'Receipt' for Cash channels, and 'Status' for transaction status query. <br>
`'mp_request_type': '',` <br>

// Optional, use this to customize the UI theme for the payment info screen, the original XDK custom.css file can be obtained at https://github.com/MOLPay/molpay-mobile-xdk-examples/blob/master/custom.css. <br>
`'mp_custom_css_url': cordova.file.applicationDirectory + 'www/custom.css',`

// Optional, set the token id to nominate a preferred token as the default selection, set "new" to allow new card only. <br>
`'mp_preferred_token': '',`

// Optional, credit card transaction type, set "AUTH" to authorize the transaction. <br>
`'mp_tcctype': '',`

// Optional, required valid credit card channel, set true to process this transaction through the recurring api, please refer the Razer Merchant Services Recurring API pdf.  <br>
`'mp_is_recurring': false,`

// Optional, show nominated channels. <br>
`'mp_allowed_channels': ['credit', 'credit3'],`

// Optional, simulate offline payment, set boolean value to enable.  <br>
`'mp_sandbox_mode': true,`

// Optional, required a valid mp_channel value, this will skip the payment info page and go direct to the payment screen. <br>
`'mp_express_mode': true,`

// Optional, extended email format validation based on W3C standards. <br>
`'mp_advanced_email_validation_enabled': true,`

// Optional, extended phone format validation based on Google i18n standards. <br>
`'mp_advanced_phone_validation_enabled': true,`

// Optional, explicitly force disable user input. <br>
`'mp_bill_name_edit_disabled': true,` <br>
`'mp_bill_email_edit_disabled': true,` <br>
`'mp_bill_mobile_edit_disabled': true,` <br>
`'mp_bill_description_edit_disabled': true,`

// Optional, EN, MS, VI, TH, FIL, MY, KM, ID, ZH. <br>
`'mp_language': 'EN',`

// Optional, Cash channel payment request expiration duration in hour. <br>
`'mp_cash_waittime': 48,`

// Optional, allow bypass of 3DS on some credit card channels. <br>
`'mp_non_3DS': true,`

// Optional, disable card list option. <br>
`'mp_card_list_disabled': true,`

// Optional for channels restriction, this option has less priority than mp_allowed_channels. <br>
`'mp_disabled_channels': ['credit']  ` <br>
`};`