5/5/2021 - add support for localaction in the DX API v1 - the target support is replaceCurrent or modalDialog - overlay is not supported. Before opening the flowaction in the modal dialog, any changes done in the current assignment will be saved in the work object. on submit of the local action, the flow action will be submitted through the DX API and the current assignment will be re-rendered. 

In other to configure the localaction, you need to make sure that the flow action is defined in the 'optional actions' in your case type see
![image](https://user-images.githubusercontent.com/29442140/117142881-3749cc80-ad7e-11eb-95e8-aef5a69aef22.png)

Once the flow action and the view is created, you can use it on a button inside a section
![image](https://user-images.githubusercontent.com/29442140/117142975-5183aa80-ad7e-11eb-8a74-8d74bd05e488.png)

For more details on the DX API
https://community.pega.com/knowledgebase/articles/pega-digital-experience-dx-api-version-1-overview/local-action-ui-action-dx-api 


3/18/2021 - fix formatting for date, time, and datetime for both v1 and v2 - correctly set the input fields for these property type and renders the read-only format - note that all formatting are not supported in the ro format.