># Streamlit-Tutorial
 
 ### テキスト表示コンポーネント
 → テキストを表示するための機能
 |ウィジェット名|機能|使用例|
 |------|------|------|
 |title()|タイトルを表示できる|st.title("hello world!!")|
 |text()|テキストを表示できる<br>Markdownを処理しない|st.text("HelloWorld!!")|
 |write()|テキストを表示できる<br>Markdownを処理する|st.write("Hello World!!")|


 ### データ表示コンポーネント
 |ウィジェット名|機能|使用例|
 |------|------|------|
 |write()|データを表示できる|val1 = 10<br>st.write(val1)|
 |dataframe()|表形式のデータ構造を表示できる|import streamlit as st<br>import pandas as pd<br>data = pd.DataFrame({'col1':[1, 2, 3], 'col2':['A', 'B', 'C']})<br>st.dataframe(data)|
 |table()|表形式のデータを静的な表として表示できる|data = pd.DataFrame({'col1':[10, 20], 'col2':['X', 'Y']})<br>st.table(data)|

 ### 入力ウィジェット（インタラクティブコンポーネント）
 → データを入力するための機能
 |ウィジェット名|機能|使用例|
 |------|------|------|
 |number_input()|数値を入力することができる|st.number_input("数字1");|
 |text_input()|１行のテキストを入力できる|st.text_input()|
 |selectbox()|セレクトボックスを表示できる|st.selectbox("計算方法", ['足し算', '掛け算'])|
 ### レイアウトコンポーネント
 → コンテンツの表示領域を整理するための機能
 |ウィジェット名|機能|使用例|
 |------|------|------|
 |sidebar|コンテンツをメイン画面の左側（側面）に配置する|st.sidebar.selectbox("計算方法", ['足し算', '掛け算'])|
 |columns()|コンテンツを水平に並べて配置する|col1, col2 = st.columns(2)<br>with col1:<br>   st.header("左側")<br>with col2:<br>  st.header("右側")|
 ||||

 ### ステータス表示コンポーネント
 |ウィジェット名|機能|使用例|
 |------|------|------|