## Android Fragments

Fragment merupakan sebuah reuseable class yang mengimplement beberapa fitur sebuah Activity. Fragment dibuat sebagai bagian dari suatu UI. Sebuah fragment harus berada di dalam sebuah activity, mereka tidak dapat berjalan sendiri tanpa adanya activity tempat mereka menempel.

Untuk menciptakan aplikasi dengan layout dinamis kita perlu menggunakan fragment. Fragment merupakan komponen yang dapat digunakan berulang-ulang untuk beberapa aktivitas UI layout. Tujuan dari fragment untuk menciptakan UI layout yang lebih dinamis dan menghindari perpindahan Activity yang berlebihan.

**Implementasi Fragment Menggunakan Bottom Navigation**
Sangat mudah untuk membuat Bottom Navigation Activity di dalam projekmu
1.  **Ketika kamu ingin menggunakan Bottom Navigation Activity kamu hanya memerlukan**
`<android.support.design.widget.BottomNavigationView />`
2.  **Buatlah projek baru dan silakan pilih Bottom Navigation Activity**
![](https://raw.githubusercontent.com/wrideveloper/miniclass-android/master/materi/topik4/Screen%20Shot%202019-01-27%20at%2016.02.44.png)
3. **Customizing Bottom Navigation View**
   * Rubahlah kode di activity_main.xml dan rubahlah menjadi berikut ini 
     ```xml
    <FrameLayout
        android:id="@+id/fragment_container"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginBottom="56dp"
        android:text="@string/title_home"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintTop_toTopOf="parent"
     </FrameLayout>
     ```