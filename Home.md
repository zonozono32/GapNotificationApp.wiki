## Fragmentの追加の仕方

#### 1. 「File」 -> 「New」 -> 「Fragment」で新しいファイルを追加

「include - factory method」と「include interface callbacks」はチェックを入れるとテンプレートが追加される。  
でもない方がスッキリして見やすいし必要な分はコード足せばいいだけなのでチェック外すこと推奨。

#### 2. Fragment遷移

下のコード参照。
遷移先Fragmentのインスタンスを生成して`replace`関数に渡す。  
`replace`関数は`R.id.container`内のFragmentを消して`newFragment`を挿入する。

        FragmentTransaction fragmentTransaction = getFragmentManager().beginTransaction();

        HogeFragment newFragment = new HogeFragment();
        fragmentTransaction.replace(R.id.container, newFragment).commit();

ちなみに最初のFragmentは`MainActivity`の`onCreate`関数内で生成している。

#### 3. NavigationDrawerへの追加

`res/menu/activity_main_drawer`の`group`内に`item`を入れれば選択肢として表示される。

    <group android:checkableBehavior="single">
        <item
            android:id="@+id/nav_main"
            android:icon="@drawable/ic_menu_camera"
            android:title="Main" />
        <item
            android:id="@+id/nav_ble"
            android:icon="@drawable/ic_menu_gallery"
            android:title="BLE" />
        <item
            android:id="@+id/nav_log_list"
            android:icon="@drawable/ic_menu_gallery"
            android:title="LOG" />
    </group>

`NavigationDrawer`の`item`を選択すると`MainActivity`の`onNavigationItemSelected`関数が呼び出される。  
`item.getItemId()`でどれが選択できるか判別できるので分岐処理。

    public boolean onNavigationItemSelected(MenuItem item) {
        FragmentTransaction fragmentTransaction = getFragmentManager().beginTransaction();

        // Handle navigation view item clicks here.
        int id = item.getItemId();

        if (id == R.id.nav_main) {
            MainFragment newFragment = new MainFragment();
            fragmentTransaction.replace(R.id.container, newFragment).commit();
        } else if (id == R.id.nav_ble) {
            BLEFragment newFragment = new BLEFragment();
            fragmentTransaction.replace(R.id.container, newFragment).commit();
        } else if (id == R.id.nav_log_list) {
            LogListFragment newFragment = new LogListFragment();
            fragmentTransaction.replace(R.id.container, newFragment).commit();
        }
        DrawerLayout drawer = (DrawerLayout) findViewById(R.id.drawer_layout);
        drawer.closeDrawer(GravityCompat.START);
        return true;
    }