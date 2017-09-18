<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <script type="text/javascript" src="js/vue.js"></script>
    <script type="text/javascript" src="js/echarts.min.js"></script>
</head>
<body>
<div>
    <div id="main" style="width: 600px;height:400px;"></div>
    <script type="text/javascript">
        var myChart = echarts.init(document.getElementById('main'));
        var vue=new Vue({
            data:{
                content:"销量图",
                title:["衬衫","羊毛衫","雪纺衫","裤子","高跟鞋","袜子"],
                series:[{
                    name: '销量',
                    type: 'bar',
                    data: [5, 20, 36, 10, 10, 20]
                }],
            },
        });
        var option = {
            title: {
                text:vue.content
            },
            tooltip: {},
            legend: {
                data:[vue.series[0].name]
            },
            xAxis: {
                data: vue.title
            },
            yAxis: {},
            series: [{
                name: vue.series[0].name,
                type: vue.series[0].type,
                data: vue.series[0].data
            }],
        };
        myChart.setOption(option);
    </script>
</div>
</body>
</html>