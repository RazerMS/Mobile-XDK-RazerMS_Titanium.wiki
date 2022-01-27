`molpay.closeMolpay();`

Notes: closeMolpay does not close remove the UI, the host application must implement it's own mechanism to close the payment module UI, 

Example: Implementing Razer Merchant Services closing mechanism at host app <br>
`closeButton = Titanium.UI.createButton({` <br>
`title: 'Close',` <br>
`top: 0,` <br>
`width: 100,` <br>
`height: 50,` <br>
`right: 0,` <br>
`backgroundColor: '#72529b',` <br>
`color: 'white'` <br>
`});` <br>

`closeButton.addEventListener('click', function () {` <br>
`molpay.closeMolpay();` <br>
`hostWin.remove(molpayView);` <br>
`});` <br>
`hostWin.add(closeButton);` <br>

The close event will also return a final result.