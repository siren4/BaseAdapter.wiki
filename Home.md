# How do I use BaseAdapter?
* #### 实现ItemViewDelegate接口
```
public final class RecommendDelegate implements ItemViewDelegate<RecommendData> {

    @Override
    public int getItemViewLayoutId() {
        //item的布局
        return 0;
    }

    @Override
    public boolean isForViewType(List<RecommendData> datas, int position) { //显示RecommendDelegate样式的规则，如列表每隔4个显示。
        //返回true才使用getItemViewLayoutId的布局样式。
        return position % 4 == 0;
    }

    @Override
    public void convert(RVBaseViewHolder holder, List<RecommendData> datas, int position) {
        //绑定数据
    }
}
```
* #### 添加item样式
```
RVBaseAdapter adapter=new RVBaseAdapter<RecommendData>();
adapter.addItemViewDelegate(new RecommendDelegate())
       .addItemViewDelegate(...);//支持添加多种item类型。
```



