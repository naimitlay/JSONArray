# JSONArray

private void createTable() {
        arrayList = new ArrayList<>();

        // JSON ডাটা লোড ও পার্স করা
        String jsonString = loadJSONFromAsset();
        if (jsonString != null) {
            try {
                JSONArray jsonArray = new JSONArray(jsonString);
                for (int i = 0; i < jsonArray.length(); i++) {
                    JSONObject obj = jsonArray.getJSONObject(i);

                    HashMap<String, String> hashMap = new HashMap<>();
                    hashMap.put("id", String.valueOf(obj.getInt("id")));
                    hashMap.put("arabic", obj.getString("arabic"));
                    hashMap.put("bangla_pronunciation", obj.getString("bangla_pronunciation"));
                    hashMap.put("english_pronunciation", obj.getString("english_pronunciation"));
                    hashMap.put("bangla_meaning", obj.getString("bangla_meaning"));

                    arrayList.add(hashMap);
                }
            } catch (JSONException e) {
                e.printStackTrace();
                Toast.makeText(this, "JSON পার্সিং সমস্যা!", Toast.LENGTH_SHORT).show();
            }
        } else {
            Toast.makeText(this, "JSON ফাইল পাওয়া যায়নি!", Toast.LENGTH_SHORT).show();
        }
    }
