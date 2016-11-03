<h1>
<a id="user-content-week-4" class="anchor" href="#week-4" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>week 4</h1>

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