
<p>git config --global user.name "your github login account"</p>

<p>git config --global user.email <a href="mailto:your@github.email.address">your@github.email.address</a></p>

<p>git config --global http.proxy <a href="http://proxy.mde.tw:3128">http://proxy.mde.tw:3128</a></p>

<p>git config --global https.proxy <a href="http://proxy.mde.tw:3128">http://proxy.mde.tw:3128</a></p>

<p>cadpb <a href="http://8888.kmol.info/?user=mdecourse&amp;repo=2016fallcadp&amp;name=bw4.py">處理分組評分連結的程式</a>:</p>

<pre>
from browser import window
content = open("2016fallcadpb_groups.txt").read()
#print(content)
result = content.splitlines()
data = ""
n = 1
for line in result:
    group = line.split(":")[1][:-1].split(",")
    #print(group)
    for i in range(len(group)):
        if i == 0:
            data +="第"+str(n)+"組組長為"+group[i]
            data += "&lt;br /&gt;&lt;a href='https://"+group[i]+".github.io/2016fallcadp_bg"+str(n)+"'&gt;bg"+str(n)+"分組網頁&lt;/a&gt;&lt;br /&gt;&lt;br /&gt;"
        data += "組員作業網頁:&lt;a href='https://"+ group[i]+".github.io/2016fallcadp_hw'&gt;"+group[i]+"&lt;/a&gt;&lt;br /&gt;&lt;br /&gt;"
    n = n + 1
    
window.open().document.write(data)
</pre>

<p>機械設計工程系主題教學:</p>

<p>主題教學課程: 計算機程式、網際內容管理、電腦輔助設計實習、協同產品設計實習</p>

<p>主題教學目的: 培養具創造力, 精通表達, 能積極融入協同產品設計流程的機械設計工程師.</p>

<ol>
<li><p>創造力 = 自學力 + 程式力 + 想像力</p></li>
<li><p>表達 = oral, text, 2D, 3D, analytical, physical</p></li>
<li><p>協同產品設計 = computer, network, tools, project</p></li>
<li><p>工業 4.0 = 高度客製化 + 高度體貼</p></li>
</ol>

<p>錄影工具:</p>

<p>Ubuntu: kazam</p>

<p>Windows: ShareX</p>

<p>ffmpeg -i in.mp4 -vf subtitles=subtitle.srt out.mp4</p>

<p>1
00:00:00,000 --&gt; 00:00:20,000
字幕內容</p>

<p>2
00:00:20,000 --&gt; 00:00:29,000
字幕內容</p>

<p>3
00:00:29,000 --&gt; 00:00:33,450
字幕內容</p>