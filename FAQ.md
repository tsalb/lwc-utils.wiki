### How do I get configure custom flow / lwc actions for my SOQL Datatable?

Please see the `soqlDatatable` specific configuration [here](https://github.com/tsalb/lwc-utils/wiki/soqlDatatable:-Configuration#allow-soql-datatable-on-app--record-page-to-launch-flow--lwc-actions).

### For a SOQL Datatable configured with flow actions, how do I get the dialog to close after I'm done with the Screen Flow?

Use the [Dialog Auto Close](https://github.com/tsalb/lwc-utils/wiki/dialogAutoCloser) Flow Screen component if you want a countdown and message before closing it.

Or, use Event Publisher as a [Local Flow Action](https://github.com/tsalb/lwc-utils/wiki/EventPublisher#local-flow-action-aura) or [Flow Screen](https://github.com/tsalb/lwc-utils/wiki/EventPublisher#flow-screen-component-lwc) component.

### For a SOQL Datatable configured with flow actions, how do I pass the selected records to the Screen Flow?

Make sure you create a Record Collection variable named `SelectedRows` as described [here](https://github.com/tsalb/lwc-utils/wiki/soqlDatatable:-Configuration#configuring-a-custom-flow-action).

### For a SOQL Datatable configured with flow actions, what do each of the required input variables do?

Refer to the table [here](https://github.com/tsalb/lwc-utils/wiki/soqlDatatable:-Configuration#configuring-a-custom-flow-action).

### I've run into a problem / unexpected behavior with a feature related to SOQL Datatable or Collection Datatable.

Please read the main [config](https://github.com/tsalb/lwc-utils/wiki/Configuration) and `soqlDatatable` specific [config](https://github.com/tsalb/lwc-utils/wiki/Configuration) pages first.

Additionally, check the limitation pages for both, [here](https://github.com/tsalb/lwc-utils/wiki/soqlDatatable:-Limitations) and [here](https://github.com/tsalb/lwc-utils/wiki/collectionDatatable:-Limitations).

If they're not listed, please submit an [issue](https://github.com/tsalb/lwc-utils/issues/new).