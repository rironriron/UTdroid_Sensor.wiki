# センサー
* このサンプルコードでは、搭載されている各種のセンサの使い方を紹介する
* 他の一般的なAPIとは異なり、継続的にデータを受信できる仕組みになっていることに注目

#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_sensor/MainActivity.java
    * ロジック
* res/layout/activity_main.xml
    * 画面レイアウト
* res/values/strings.xml
    * 文字列の定義

## SensorManager API
* センサは何かを検知する目的で継続的に利用することが多い
* 何度もセンサ値を取得するのは面倒なので、センサ値が変化した時にOSがアプリに通知する仕組みになっている
* センサの種類を指定して利用登録を行うと、そのセンサの情報だけが通知される

#### 利用登録
* センサイベントのリスナを実装することを宣言する
    * センサデータを受け取る窓口があることを明示する意味合い
```
public class MainActivity extends Activity implements SensorEventListener {
```

* アプリ起動時にセンサマネージャを初期化する
* 種類を指定して、端末に搭載されているセンサの一覧を取得する（搭載されているセンサ種別は機種依存）
    * TYPE_ACCELEROMETER（加速度）
    * TYPE_ORIENTATION（端末の向き）
    * TYPE_PROXIMITY（近接）
    * TYPE_LIGHT（照度）
    * TYPE_TEMPERATURE（温度）
    * など
* 所望のセンサがあれば、更新頻度を指定して利用登録する（更新間隔は機種依存）
    * SENSOR_DELAY_FASTEST（限界まで高い頻度）
    * SENSOR_DELAY_GAME（ゲーム用に高めの頻度）
    * SENSOR_DELAY_NORMAL（通常の頻度）
    * SENSOR_DELAY_UI（最低限の頻度）
```
        /* センサマネージャの初期化 */
        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);

        /* 加速度センサの取得 */
        List<Sensor> sensorList = sensorManager.getSensorList(Sensor.TYPE_ACCELEROMETER);
        if (sensorList.size() > 0) {
            /* あれば1番目を取得 */
            Sensor sensor = sensorList.get(0);
            /* 加速度センサの利用登録。第3引数は要求する更新頻度 */
            sensorManager.registerListener(this, sensor, SensorManager.SENSOR_DELAY_UI);
        }
```

#### 通知を受け取る
* どのセンサ値が変化した時もonSensorChangedというメソッドが呼ばれるので、センサ種別で条件分岐する
* センサ値はevent.valuesに配列で入って来るが、何番目に何が入っているかは明示されていない
    * とはいえ、加速度センサなら[X軸,Y軸,Z軸]の順、方位センサなら[方位,ピッチ,ロール]の順がデファクト
```
    /**
     * 利用登録したセンサの内、最低1つのセンサ値が変化した時に呼ばれる
     */
    @Override
    public void onSensorChanged(SensorEvent event) {
        /* センサの種類で条件分岐 */
        switch(event.sensor.getType()) {
            case Sensor.TYPE_ACCELEROMETER:
                /* 画面に表示 */
                accelerometerX.setText( getString(R.string.accelerometer_x) + event.values[0] );
                accelerometerY.setText( getString(R.string.accelerometer_y) + event.values[1] );
                accelerometerZ.setText( getString(R.string.accelerometer_z) + event.values[2] );
                break;
            case Sensor.TYPE_ORIENTATION:
                /* 画面に表示 */
                azimuth.setText( getString(R.string.azimuth) + event.values[0] );
                pitch.setText( getString(R.string.pitch) + event.values[1] );
                roll.setText( getString(R.string.roll) + event.values[2] );
                break;
            case Sensor.TYPE_PROXIMITY:
                /* 画面に表示 */
                proximity.setText( getString(R.string.proximity) + event.values[0] );
                break;
            case Sensor.TYPE_LIGHT:
                /* 画面に表示 */
                light.setText( getString(R.string.light) + event.values[0] );
                break;
            case Sensor.TYPE_TEMPERATURE:
                /* 画面に表示 */
                temperature.setText( getString(R.string.temperature) + event.values[0] );
                break;
        }
    }
```

#### 登録解除
* アプリの終了時に忘れずに登録解除しておく
```
        /* センサの利用登録を解除する */
        sensorManager.unregisterListener(this);
```

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)