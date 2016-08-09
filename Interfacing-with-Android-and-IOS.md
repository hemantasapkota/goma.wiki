## 

## Making calls to the GO layer

For best performance, all calls to the GO layer should be made through the background thread. The UI thread should only be used for updating the views.

On Android, you can use something like [Bolts](https://github.com/BoltsFramework/Bolts-Android). Example:

``` Java

       final Spinner unitsSpinner = (Spinner) d.findViewById(R.id.listCaloricUnit);

       Task.callInBackground(new Callable<Object>() {
            @Override
            public Object call() throws Exception {

                byte[] data = Fandroid.GetUnits();
                String unitsJson = new String(data, "UTF-8");

                JSONObject jo = new JSONObject(unitsJson);
                JSONArray jarr = jo.getJSONArray("units");

                for(int i = 0; i < jarr.length(); i++) {
                    units.add(jarr.get(i).toString());
                }

                return null;
            }
        }).continueWith(new Continuation<Object, Object>() {
            @Override
            public Object then(Task<Object> task) throws Exception {
                unitsSpinner.setAdapter(units);
                return null;
            }
        }, Task.UI_THREAD_EXECUTOR);
```