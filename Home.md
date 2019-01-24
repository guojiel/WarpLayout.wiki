Welcome to the WarpLayout wiki!

![](https://github.com/guojiel/WarpLayout/blob/master/imges/image1.png)

上图所示，我们需要实现一个UI需求
1.  B View展示在A View的右侧(这个so easy a!!!)
1.  A View不能把B View挤没了，A的最大宽度是(parentWidth - BViewWidth),AView 宽度没有超过这个值时，它的宽度又是自身的宽度

如下图示例：

![](https://github.com/guojiel/WarpLayout/blob/master/imges/image2.png)

gradle集成：

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}

	dependencies {
	        implementation 'com.github.guojiel:WarpLayout:1.0.3'
	}

用法示例：

        <com.guojiel.library.WarpHLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#66000000"
            android:layout_marginLeft="3dp"
            android:layout_marginRight="3dp"
            android:layout_marginTop="3dp">
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:singleLine="true"
                android:ellipsize="end"
                app:wl2KeepSelfSize="false"
                android:text="但愿余心无杂念，不辞平静过此生！"
                android:textColor="#FFFFFF"
                android:textSize="14sp"/>

            <ImageView
                android:layout_width="25dp"
                android:layout_height="25dp"
                android:src="#ff00ff"
                android:layout_marginLeft="3dp"/>

            <ImageView
                android:layout_width="25dp"
                android:layout_height="25dp"
                android:src="#FF0000"
                android:layout_marginLeft="3dp"/>

        </com.guojiel.library.WarpHLayout>


属性说明：
* wl2KeepSelfSize 默认是true，true表示改View使用自己的原始宽度，false表示改View的最大宽度是父View宽度减其他View宽度后剩余的宽度，注意:这里子View中有且只能有一个子View的wl2KeepSelfSize属性为false
* wl2Gravity 子View在父View中的位置描述
    * wl2Top 子View在父View中顶部对齐
    * wl2Center 子View在父View中居中对齐
    * wl2Bottom 子View在父View中底部对齐

----END----