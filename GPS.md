## GPSを使ったGoogleMapとの連携方法
GPSを使用して位置情報取得
```java
//緯度取得
location.getLatitude();
//経度取得
location.getLongitude();
```

URLを指定してブラウザを起動する
```java
Uri uri = Uri.parse(“http://android.roof-balcony.com/”);
Intent i = new Intent(Intent.ACTION_VIEW,uri);
startActivity(i);
```

目的地を指定するためのURL
https://www.google.co.jp/maps/place/緯度,経度