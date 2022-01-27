Step 1 - Pass the molpayview Titanium View Container to MOLPay object <br>
`molpay.setMolpayView(molpayView);`

Step 2 - Start the payment UI with payment details and callback function <br>
`molpay.startMolpay(paymentDetails, molpayCallback);`

Step 3 - Host open Window <br>
`hostWin.open();`