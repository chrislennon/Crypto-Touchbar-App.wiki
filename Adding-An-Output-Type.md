Adding a new output type is done by modifying the python template. The file is `/templates/crypto_price.py`.

In this file there is a if, elif conditional chain approximately [line 42](https://github.com/chrislennon/Crypto-Touchbar-App/blob/master/templates/crypto_price.py#L42)

The condition checks e.g. `elif (output_type is "simple"):` refer to selection options within `/index.html` the options are created within the `<div id="varianceoptions">` section and consist of a label field describing the option, and an input field.

For example (simple indicator):

index.html
```
<input id="simple-trend" type="radio" name="variance-type" data-variance="simple">
<label for="simple-trend">Simple indicator based on opening ( ▲/▼ )</label>
```

crypto_price.py
```
elif (output_type is "simple"):
    print(fiat_symbol + current + " " + trend)
```

The important tie between these two files is the `data-variance` field and `output_type` comparison in the if statement.

The output logic can be fully customised and additional code can be added where needed within the python template.