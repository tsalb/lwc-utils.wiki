## Configuring Actions for SOQL Datatable

See `soqlDatatable` [configuration](https://github.com/tsalb/lwc-utils/wiki/soqlDatatable:-Configuration).

## Opening Modals / Dialogs using the `messageService.dialogService()` API

Place `MessageServiceHandler` somewhere on each App / Record Page you want to open a Modal / Dialog. This also applies for any custom flow / lwc actions created by `soqlDatatable`.

Alternatively, use the Utility bar to house a icon-less text-less, "hidden" component. `MessageServiceHandler` must be connected to the DOM since it implements Lightning Message Service for event communication, so it can't be used as a background component.

## Closing Modals / Dialogs launched using the `messageService.dialogService()` API

Use `messageService` or `eventPublisher` to send a `closedialog` event.