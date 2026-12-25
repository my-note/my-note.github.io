# my-note.github.io
1-1
A数据标注
B全样检验
C判定标注数据是否合格
不合格，返工
2-1
<1>cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
<2>cv2.flip(img, 1)
<3>plt.imshow(img_flip)

2-2
<1>cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
<2>img.shape
<3>cv2.getRotationMatrix2D((cols / 2, rows / 2), 15, 1)

题3
<1>df.duplicated()
<2>df.drop_duplicates()
<3>df.drop_duplicates()
<4>df_clean.to_csv('comment_cleaned.csv', index=False)
print('清洗后的数据已导出为 comment_cleaned.csv')

题4
<1>random.shuffle(fs) 
<2>0.6
<3> os.mkdir(trainPath)
<4>os.mkdir(testPath)
<5>shutil.copy(path+f, trainPath+f)
<6>shutil.copy(path+f, testPath+f)

题5
5-1
ssh nle@192.168.60.39
yes
12345678
pwd

5-2
改IP，改网关，网服务器，点击应用配置
ssh nle@192.168.20.12
yes
12345678
nmcli device show eth0

题6
A当前接待模式是否为"人工优先"
B当前是否有空闲人工坐席
C机器人能否完成本次接待

题7
本专题围绕数据标注岗位的核心技能，按“数据定义 → 数据归纳方法 → 数据标注工具介绍 → 标注数据审核”的顺序展开。


考核方式
考核采用“ 实操 + 理论”，60 分合格，重点考核标注规范执行与标注质量。
考核项目	考核方式与内容
实操考核	使用标注工具独立完成 200 条数据标注、30 条标注数据审核；标注准确率≥95%、标签一致性合格、审核记录完整方可得分。
理论考核	闭卷笔试 60 分钟，含单选、多选、判断与简答，覆盖数据定义、数据归纳方法、标注工具操作与审核规则。
合格标准：百分制，60 分及以上为合格。
