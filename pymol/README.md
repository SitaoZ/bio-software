## PyMOL 

## PyMol概述
- Pymol名字的来源：“Py”表示该软件基于python计算机语言，“Mol”则是英文分子（molecule）的缩写，表示该软件用来显示分子结构
- 主要功能：创作高品质的小分子或是生物大分子（特别是蛋白质）的三维结构图像
- 软件的作者宣称，在所有正式发表的科学文献中的蛋白质结构图像中，有四分之一是使用PyMOL来制作
- 网站：http://www.pymol.org/
- DOC: https://pymol.org/dokuwiki/doku.php?id=command:zoom

### PyMol 语法

- Action
- Show
- Hide
- Label
- Color

### PymMol 操作

- 显示所有残基编号  
```bash
# 为每个氨基酸的α碳（CA）位置标记上该残基的编号
label name CA, resi

# 去除编号
label name CA, ""
```

- 选择选定的残基  
鼠标单击残基，在sele栏目选择L，选择residual

```bash
# 选择第100-150位残基
select active_site, resi 100-150

```

- 重命名对象
```bash
set_name PLD6_WT_ligand_3d, ligand
```

- 拆分多对象档案（Multi-state SDF）
```bash
save top1_pose.sdf, ligand, state=1
```


- 显示亲水和疏水氨基酸  
```bash
# 疏水氨基酸有9个：Gly,Ala,Val,Leu,Ile,Pro,Phe,Met,Trp
# 非电极性（亲水）氨基酸有6个：Ser,Thr,Cys,Asn,Gln,Tyr
# 命令行输入如下命令
color yellow, resn Gly+Ala+Val+Leu+Ile+Pro+Phe+Met+Trp
as sphere, resn Gly+Ala+Val+Leu+Ile+Pro+Phe+Met+Trp
as sphere,   resn Ser+Thr+Cys+Asn+Gln+Tyr+Asp+Glu+Arg+Lys+His
color blue,  resn Ser+Thr+Cys+Asn+Gln+Tyr+Asp+Glu+Arg+Lys+His
```

- 移动标签    
将模式切换至3-Button Editing, 按住Ctrl， 鼠标拖动标签字符即可

- 切换白色背景    
Display -> Background -> White
```bash
bg_color white
```

- 显示序列  
File -> Get PDB -> PDB ID : 1gtf -> Download
点击SEQ显示序列  

- 旋转图像   
对准图像的任意处点住鼠标左键然后移动鼠标

- 放大/缩小图像   
对准图像的任意处点住鼠标右键然后移动鼠标：向上是缩小，向下则是放大。

```bash
zoom  
zoom complete=1 
zoom 142/, animate=3 
zoom (chain A) 
```
- 移动图像    
对准图像的任意处点住鼠标中键或者滚轮，然后移动鼠标；或者 按住Ctrl 点击左键，移动即可。

- 显示表面     
show -> surface
Setting -> Transparency -> Surface -> 80%

- 发表模式     
Action -> present -> publication

- 直选中DNA
```bash
select dna, resn DA+DC+DG+DT
```
- 选中蛋白质
```bash
select protein_chain, chain A
```

- 精确选择并标记蛋白质 143 位残基
```bash
# 1. 选择所有蛋白质原子（排除DNA）
select protein, polymer.protein

# 2. 在蛋白质中选择143号残基（指定链ID更准确）
select res143_protein, resi 143 and polymer.protein

# 3. 标记该残基（显示残基编号和名称）
label res143_protein, "143-%s" % (resn)

# 4. 高亮显示该残基
show sticks, res143_protein
color red, res143_protein
```

- 图像保存
```bash
png saveID.png, 16.93cm, 16.93cm, dpi=300
save saveID.png
```

- 显示链的编号
```bash
# 加载你的LDLR结构
load /Users/zhusitao/Downloads/AF-P01130-F1-model_v6.pdb, LDLR_model

# 列出这个结构的所有链ID
print(cmd.get_chains("LDLR_model"))

```

- 计算静电势能

真空环境（Vacuum）下快速计算蛋白质的的静电势能（Electrostatic Potential, ESP）
```bash
util.protein_vacuum_esp("WT", mode=2, quiet=0)
```

- 配体的几何中心
```bash
print(cmd.centerofmass("ligand"))
```

- B factor 着色

spectrum b：根据 B-factor （在 AlphaFold 中代表 pLDDT 预测可信度）的数值原子或残基着色。  
red_yellow_green_cyan_blue：设定从红色（最低）到蓝色（最高）的渐变色谱。  
minimum=50, maximum=90：将数值范围控制在 50 到 90 之间（低于 50 会显示为红色极低可信度，高于 90 则维持为蓝色最高可信度）  

```bash
spectrum b, red_yellow_green_cyan_blue, minimum=50, maximum=90
```

- ALphaFold3四色  
直接使用AF3的四色代码着色
```
set_color af_dark_blue, [0.00, 0.33, 0.84]
set_color af_light_blue, [0.40, 0.80, 0.95]
set_color af_yellow, [1.00, 0.86, 0.07]
set_color af_orange, [1.00, 0.49, 0.27]
color af_orange, b < 50
color af_yellow, b > 49.999 and b < 70
color af_light_blue, b > 69.999 and b < 90
color af_dark_blue, b > 89.999

```

### AlphaFold3   
AlphaFold3预测的蛋白质之间的互作，使用PyMOL进行查看[example](https://www.bilibili.com/video/BV1Qt8iesE4e/?vd_source=16694f427952f2c01f3659ee0722320a)


- step 1  AlphaFold3预测     
[AlphaFold3](https://alphafoldserver.com/) 预测互作，产生cif文件，一般选择model_0.cif(互作效果最好的)

- step 2  导入文件    
[PyMOL](https://pymol.org/)导入cif文件，更改背景色 `Display` -> `Background` -> `White`

- step 3 更名和改色     
`Mouse` -> `Selection Mode` -> `Chains`
点选其中任意一条蛋白质链，选择之后，进行更名 `A` -> `rename selection` ,输入自己蛋白质的名字，紧接着改色`C` -> `color` -> `blue` (任意选一色)
将图层的状态变成非选；接着点击第二条链，重复 `A` -> `rename selection`，输入自己蛋白质的名字，紧接着改色`C` -> `color` -> `cyans` -> `cyan` (任意选一色)

- step 4 选择氢键    
对任意（蛋白链二选一）图层操作即可，`A` -> `Find` -> `polar contacts` -> `to other atoms in object`
出现淡黄色的小棒，即氢键；接着标出氢键，首先显示出棍状结构，点击其中一个蛋白质的图层，选`S` -> `show sticks`，
接着选第二个蛋白图层，选`S` -> `show sticks`；然后将Chanins变成氨基酸残基Residuals, `Mouse` -> `Selection Mode` -> `Residuals`
;接着，放大，调整位置，选择氢键连接的末端的残基，放大缩小仔细查看，标记全部的氢键。最后隐藏两者的棍棒结构，`H` -> `hide sticks`, 两个图层均完同样的`hide sticks`;
发现Cartoon结构干扰视觉判断，选择`Setting` -> `Transparency` -> `Cartoon` -> `80%`,将透明度设为80%。选择氢键那个图层，选择`S` -> `sticks`

- step 5 标记位点    
选择氢键图层，`L` -> `residuals`; 点击编辑操作`3-Button Viewing` -> `3-Button Editing`, 按住`Ctrl`键，长按鼠标左键可以对标签进行拖拉操作，
`Ctrl + z`取消操作。移动好之后，可以添加连接线`Setting` -> `Label` -> `Show Connectors`,这时候互作位点图片就做好了

- step 6 图片保存   
全局图，局部图，变化角度保存即可



### 查看AlphaFold3预测的两个蛋白质互作结果
[refer](https://zhuanlan.zhihu.com/p/662394976)

- 1.打开名字为0.cif的文件,点击右侧的S按钮可以改变显示的模式   
- 2.菜单栏Displaced->sequence，显示sequence   
- 3.在命令行键入命令，修改链的颜色（如果是两条蛋白序列，默认的名称是A和B）  
```bash
sele Chain A                   #select Chain A
set_name sele,seleA            #rename Chain A

sele Chain B                   #select Chain B
set_name sele,seleB            #rename Chain B    
```
之后，右侧面板会增加两个object，seleA，seleB    
点击C按钮，更改seleA和seleB的颜色，分别改为green和blue  

- 4.查看互作区域
下载这个脚本保存到本地，命名为InterfaceResidues.py  
```bash
from pymol import stored
 
def interfaceResidues(cmpx, cA='c. A', cB='c. B', cutoff=1.0, selName="interface"):
	"""
	interfaceResidues -- finds 'interface' residues between two chains in a complex.
 
	PARAMS
		cmpx
			The complex containing cA and cB
 
		cA
			The first chain in which we search for residues at an interface
			with cB
 
		cB
			The second chain in which we search for residues at an interface
			with cA
 
		cutoff
			The difference in area OVER which residues are considered
			interface residues.  Residues whose dASA from the complex to
			a single chain is greater than this cutoff are kept.  Zero
			keeps all residues.
 
		selName
			The name of the selection to return.
 
	RETURNS
		* A selection of interface residues is created and named
			depending on what you passed into selName
		* An array of values is returned where each value is:
			( modelName, residueNumber, dASA )
 
	NOTES
		If you have two chains that are not from the same PDB that you want
		to complex together, use the create command like:
			create myComplex, pdb1WithChainA or pdb2withChainX
		then pass myComplex to this script like:
			interfaceResidues myComlpex, c. A, c. X
 
		This script calculates the area of the complex as a whole.  Then,
		it separates the two chains that you pass in through the arguments
		cA and cB, alone.  Once it has this, it calculates the difference
		and any residues ABOVE the cutoff are called interface residues.
 
	AUTHOR:
		Jason Vertrees, 2009.		
	"""
	# Save user's settings, before setting dot_solvent
	oldDS = cmd.get("dot_solvent")
	cmd.set("dot_solvent", 1)
 
	# set some string names for temporary objects/selections
	tempC, selName1 = "tempComplex", selName+"1"
	chA, chB = "chA", "chB"
 
	# operate on a new object & turn off the original
	cmd.create(tempC, cmpx)
	cmd.disable(cmpx)
 
	# remove cruft and inrrelevant chains
	cmd.remove(tempC + " and not (polymer and (%s or %s))" % (cA, cB))
 
	# get the area of the complete complex
	cmd.get_area(tempC, load_b=1)
	# copy the areas from the loaded b to the q, field.
	cmd.alter(tempC, 'q=b')
 
	# extract the two chains and calc. the new area
	# note: the q fields are copied to the new objects
	# chA and chB
	cmd.extract(chA, tempC + " and (" + cA + ")")
	cmd.extract(chB, tempC + " and (" + cB + ")")
	cmd.get_area(chA, load_b=1)
	cmd.get_area(chB, load_b=1)
 
	# update the chain-only objects w/the difference
	cmd.alter( "%s or %s" % (chA,chB), "b=b-q" )
 
	# The calculations are done.  Now, all we need to
	# do is to determine which residues are over the cutoff
	# and save them.
	stored.r, rVal, seen = [], [], []
	cmd.iterate('%s or %s' % (chA, chB), 'stored.r.append((model,resi,b))')
 
	cmd.enable(cmpx)
	cmd.select(selName1, None)
	for (model,resi,diff) in stored.r:
		key=resi+"-"+model
		if abs(diff)>=float(cutoff):
			if key in seen: continue
			else: seen.append(key)
			rVal.append( (model,resi,diff) )
			# expand the selection here; I chose to iterate over stored.r instead of
			# creating one large selection b/c if there are too many residues PyMOL
			# might crash on a very large selection.  This is pretty much guaranteed
			# not to kill PyMOL; but, it might take a little longer to run.
			cmd.select( selName1, selName1 + " or (%s and i. %s)" % (model,resi))
 
	# this is how you transfer a selection to another object.
	cmd.select(selName, cmpx + " in " + selName1)
	# clean up after ourselves
	cmd.delete(selName1)
	cmd.delete(chA)
	cmd.delete(chB)
	cmd.delete(tempC)
	# show the selection
	cmd.enable(selName)
 
	# reset users settings
	cmd.set("dot_solvent", oldDS)
 
	return rVal
 
cmd.extend("interfaceResidues", interfaceResidues)
```
点击菜单栏file->run script -> InterfaceResidues.py, 运行脚本。    
之后，在命令行键入命令(your_projec_name替换成你的projectname)    
这里换成fold_2025_04_12_14_54_ampka_hspa9   
```bash
interfaceResidue your_projec_name, Chain A, Chain B
```
之后，右侧面板多了一个interface object, 这个里面是互作区域。  
修改个interface object的颜色为red, 可以看到红色的为互作区域    

修改显示模式，点击all->H->hide everything，all->S->sticks  
或者
修改显示模式，点击all->H->hide everything，all->S->spheres, 红色为互作区域   
在sequence panel可以看到具体哪些氨基酸互作（红色的为互作氨基酸）   

- 5.查看极性共价键     
修改显示模式为sticks，点击all->H->hide everything，all->S->sticks  

点击其中一条链的A->find->polor contacts->to any atoms, 可以看查看极性键，  

点击S->lables, 可以显示共价键的键长，单位是Å。  


### pymol 显示PDB结构，显示颜色
1.使用 spectrum 命令  
pymol命令行输入
```bash
# 从UniProt/AlphaFold下载的PDB文件，其pLDDT分数存储在B-factor列
# 这行命令会按照B-factor值从低到高，用蓝-白-红的渐变给蛋白质上色
spectrum b, rainbow_rev, minimum=50, maximum=90
```

解释：  

`spectrum b`：指定使用B-factor列的数据来进行着色。  
`rainbow_rev`：这是颜色方案。AlphaFold通常用蓝色表示高置信度（高分），红色表示低置信度（低分）。rainbow_rev 正好是蓝-白-红的渐变，与之一致。你也可以用 blue_white_red 。  
`minimum=50, maximum=90`：这是pLDDT分数的范围。设置这个范围后，得分高于90的都会显示为深蓝色，低于50的显示为深红色，中间则平滑过渡。这个范围是根据AlphaFold的评分标准来的，能让着色效果和UniProt网站上看到的非常接近。

2.PDB插件

PyMOL有一个官方的PDB插件，它可以自动从PDB数据库获取结构，并应用一些常见的着色方案，比如显示不同的分子或结构域。

不过，这个插件主要是为PDB数据库中的实验结构设计的，它不一定能完美再现UniProt上为AlphaFold结构定制的pLDDT着色。如果你的目标是通用着色，方法一更直接有效；如果你想探索蛋白质的不同结构域，可以试试这个插件：

点击PyMOL菜单栏的 Plugin -> Plugin Manager。

在 Repositories 或 Installed 标签页中找到并加载 PDB 插件。

之后在 Plugin 菜单下就会出现 PDB Analysis 的相关选项，你可以输入PDB ID进行探索


### pymol 着色 AF3预测的结构

第一步：配置和显示

```bash
# 只显示蛋白质Cartoon结构
hide everything, all
show cartoon, polymer.protein

# 按照AlphaFold标准pLDDT配色
color 0x0053D6, polymer.protein
color 0x65CBF3, (polymer.protein and b < 90)
color 0xFFDB13, (polymer.protein and b < 70)
color 0xFF7D45, (polymer.protein and b < 50)

# 设置白色背景
bg_color white

# 优化显示
set cartoon_fancy_helices, 1
set antialias, 2

# 调整结构显示
orient polymer.protein
zoom polymer.protein

```
这段代码不需要知道你的 蛋白 对象名称，因为 polymer.protein 会选择当前加载的所有蛋白质原子。如果 PyMOL 中还加载了其他蛋白，也会一起着色；此时可以将 polymer.protein 替换为你的 TTLL2 对象名称。

第二步：AF3 原始 .cif 文件通常将 pLDDT 存放在 B-factor 字段，PyMOL 中对应 b。可以输入：

```bash
iterate (polymer.protein and name CA and resi 100), print(resi, b)
```

第三步：导出图片

```bash
set ray_opaque_background, off
set ray_shadows, off
png ID_plddt.png, width=2400, height=1800, dpi=300, ray=1
save ID_plddt.pse
```

### 命令行显示全部氢键
```bash
# 寻找配体与蛋白之间距离小于3.5Å的所有原子对
dist hbonds, ligand, protein, cutoff=3.5

# 参数说明：

# hbonds：给生成的虚线对象起的名字。
# ligand 和 protein：请替换为你文件中的具体对象名。
# cutoff=3.5：距离阈值（埃）。你可以根据需要调整这个值（例如，尝试3.0到4.0）。

```
### 加氢原子
全部对象都加氢
```bash
h_add all
```
### 显示全部氢键所在的氨基酸位置
```bash
# 假设配体对象名为 ligand，蛋白对象名为 protein
dist hbonds, ligand, protein, cutoff=3.5
# 获取与配体距离<3.5的蛋白原子列表，然后扩展到残基
select contacts, (protein within 3.5 of ligand)
# 高亮这些残基：显示为sticks和surface或其他
show sticks, contacts
color red, contacts
# 添加标签
label contacts, resn+" "+resi
# 或者 one letter 显示
# label contacts, one_letter(resn) + resi
# 调整标签样式
set label_font_id, 5
set label_size, 0.5
```
### 全部氢键所在的氨基酸位置写入文件
```bash
# 打开（或创建）一个名为 'contacts_list.txt' 的文件用于写入
f = open("contacts_list.txt", "w")

# 遍历 'contacts' 选择中的所有Cα原子
# 将每个残基的三字母代码(resn)和残基编号(resi)写入文件
# iterate contacts & n. ca, f.write("%s %s\n" % (resn, resi))
# 看全部的原子
iterate contacts, f.write("%s %s\n" % (resn, resi))


# 关闭文件
f.close()
```

### 小分子和蛋白互作位点输出（详细版）
```bash
# 1. 分别选择小分子和蛋白
select ligand_sel, model 67604-48-2_932
select protein_sel, model TTLL2_pure

# 2. 显示接触虚线和距离标签
dist hbonds, ligand_sel, protein_sel, cutoff=2.0, mode=0, reset=1
enable hbonds
show dashes, hbonds
show labels, hbonds
set dash_color, yellow, hbonds
set dash_width, 2.5, hbonds
set label_distance_digits, 2

# 3. 选择接触原子，并扩展到完整残基
select contacts, byres (protein_sel within 2.0 of ligand_sel)

show sticks, contacts or ligand_sel
color red, contacts

# 每个残基只标注一次，避免重复标签
label contacts, ""
label contacts and name CA, "%s/%s%s" % (chain,resn,resi)
set label_size, 14

# 4. 导出接触原子对及其距离
python
from pymol import cmd
import os

cutoff = 2.0
state = 1

pairs = cmd.find_pairs(
    "ligand_sel",
    "protein_sel",
    state1=state,
    state2=state,
    cutoff=cutoff,
    mode=0
)

outfile = os.path.abspath("contacts_list4.txt")

with open(outfile, "w", encoding="utf-8") as f:
    f.write(
        "Ligand_object\tLigand_resn\tLigand_resi\t"
        "Ligand_atom\tLigand_index\t"
        "Protein_object\tProtein_chain\tProtein_resn\t"
        "Protein_resi\tProtein_atom\tProtein_index\tDistance_A\n"
    )

    for ligand_ref, protein_ref in sorted(set(pairs)):
        ligand_atom_sel = "(model %s and index %d)" % ligand_ref
        protein_atom_sel = "(model %s and index %d)" % protein_ref

        a = cmd.get_model(ligand_atom_sel, state=state).atom[0]
        b = cmd.get_model(protein_atom_sel, state=state).atom[0]

        distance = cmd.get_distance(
            ligand_atom_sel,
            protein_atom_sel,
            state=state
        )

        f.write(
            "%s\t%s\t%s\t%s\t%d\t"
            "%s\t%s\t%s\t%s\t%s\t%d\t%.3f\n"
            % (
                ligand_ref[0], a.resn, a.resi, a.name, a.index,
                protein_ref[0], b.chain, b.resn, b.resi,
                b.name, b.index, distance
            )
        )

print("Contact atom pairs: %d" % len(set(pairs)))
print("Saved to: " + outfile)
python end

```

### 查看残基编号和链 ID
```bash
# 快速改变A链颜色
color red, chain A
# 查看残基编号和链 ID
iterate all, print ("%s %s %s" % (chain, resn, resi))
# cmd
from pymol import cmd
chains = cmd.get_chains('all')
print(chains)
```

### 显示两个蛋白的 互作位点，透明其他位置
```bash
# 1. 确保有氢原子（若 PDB 无氢则添加）
h_add prot1
h_add prot2

# 2. 找出两个蛋白之间的所有氢键，保存到对象 "hbonds"
distance hbonds, prot1, prot2, mode=2, cutoff=3.5

# 3. 获取氢键涉及的所有原子 ID 列表（来自测量对象 "hbonds"）
#    PyMOL 的 distance 对象会包含两条 dash 和参与的原子。
#    提取这些原子的残基标识符。
select hb_atoms, hbonds  # 选择 hbonds 对象中的所有原子
# 从这些原子得到所属的残基（扩展选择到整个残基）
select hb_residues, byres (hbonds)

# 4. 查看哪些残基被选中（可选）
show sticks, hb_residues
color red, hb_residues

# 5. 将整个蛋白的卡通和线条设置为高透明（透明度 0.9）
set cartoon_transparency, 0.9, prot1
set cartoon_transparency, 0.9, prot2
# 若使用表面表示，也可设置表面透明度
# set surface_transparency, 0.8, prot1

# 6. 让非互作残基的 sticks 不可见，只留下 cartoon 透明背景
hide sticks, prot1
hide sticks, prot2

# 7. 高亮显示互作残基：用 sticks + spheres，鲜艳颜色，且不透明
show sticks, hb_residues
show spheres, hb_residues
set sphere_scale, 0.3, hb_residues
color yellow, hb_residues

# 可选：为两个蛋白的互作残基分别着色
# color red, prot1 & hb_residues
# color blue, prot2 & hb_residues

# 8. 清理视图：关闭距离对象显示的虚线（保留也可，但可能杂乱）
hide labels, hbonds
hide dashes, hbonds
# 若不想显示距离对象，可删除： delete hbonds
```
### 显示
```bash
select interface_prot1, (prot1 within 4.5 of prot2)
select interface_prot2, (prot2 within 4.5 of prot1)
show sticks, interface_prot1
show sticks, interface_prot2
color red, interface_prot1
color blue, interface_prot2
label interface_prot1, resn[0] + " " + resi
label interface_prot2, resn[0] + " " + resi
set label_font_id, 5
set label_size, 0.5
set label_color, yellow
set label_outline_color, black
hide everything, prot1
hide everything, prot2
show sticks, interface_prot1
show sticks, interface_prot2
show cartoon, prot1
show cartoon, prot2
set cartoon_transparency, 0.7, prot1
set cartoon_transparency, 0.7, prot2
png interface.png, dpi=300
```
### stick 透明化
```bash
# 先显示为棍状
show sticks, hbond_residues

# 再设置透明度（0.9 = 几乎完全透明，0.0 = 完全不透明）
set stick_transparency, 0.9, hbond_residues
```
### pymol 保存图片
```bash
# 显示当前的工作目录
pwd
import os; print(os.getcwd())
png interation_snapshot.png, dpi=300
```

### 显示小分子配体的全部元素
```bash
# 显示配体的元素标签
label ligand, elem
# ligand ：请替换为你文件中的具体对象名。
```

### 放宽参数寻找氢键
```bash
# 修改氢键检测的距离阈值（默认 3.2 Å）
set h_bond_cutoff_center, 3.6

# 修改角度阈值（默认 90 度）
set h_bond_cutoff_edge, 60

# 然后重新运行
find polar contacts, ligand, protein
# ligand 和 protein：请替换为你文件中的具体对象名。
```
### Mac OS magic mouse 平移图形
```bash
button left, alt, movxy
⌥ Option + 左键拖动 = 平移
```

### pymol 输出两条链互作的氨基酸对及距离

只需要修改`chain A`和`chain B`的名称，或者不需要修改，因为导入两条互作蛋白时，AB链自动赋予了。

```bash
select interface, byres ((chain A within 3.5 of chain B) or (chain B within 3.5 of chain A))
show sticks, interface
label interface and name CA, "%s-%s%s" % (chain, resn, resi)
```

```bash
python
import csv

pairs = {}

# 获取两条链的原子坐标
atoms_A = cmd.get_model("chain A").atom
atoms_B = cmd.get_model("chain B").atom

for a in atoms_A:
    for b in atoms_B:
        dx = a.coord[0] - b.coord[0]
        dy = a.coord[1] - b.coord[1]
        dz = a.coord[2] - b.coord[2]
        dist = (dx*dx + dy*dy + dz*dz)**0.5

        if dist <= 3.5:
            key = (a.resi, a.resn, b.resi, b.resn)

            if key not in pairs or dist < pairs[key]:
                pairs[key] = dist

with open("interface_pairs.csv", "w") as f:
    writer = csv.writer(f)
    writer.writerow([
        "Chain_A_Residue",
        "Chain_B_Residue",
        "Min_Distance_A"
    ])

    for (ra, na, rb, nb), dist in sorted(pairs.items()):
        writer.writerow([
            f"{na}{ra}",
            f"{nb}{rb}",
            round(dist, 3)
        ])

python end
```
这种方法计算的是两个残基之间的最近原子距离，包含氢键、范德华接触等，并不都是氢键。此外，双重原子循环对较大蛋白可能运行较慢。


### pymol 查看导入信息
```bash
# 输出结构的名称
print(cmd.get_names("objects"))

# 打印出所有链的信息
print(cmd.get_chains())

# 输出小分子配体的信息
# Hetero Atoms代表所有非标准氨基酸或核酸
print(set([atom.resn for atom in cmd.get_model("hetatm").atom]))
```

### 结构重合比对

适用于比较蛋白的野生型和突变体的结果
```bash
# 序列导向重叠
# 适用序列相似度高（通常 > 30%）的同源蛋白
# 运行较快
align mobile_obj target_obj

# 结构导向重叠
# 适用序列相似度低（< 30%），但折叠（Fold）相似的蛋白
# 运行较慢
super mobile_obj target_obj

```

```bash
# 查看指定对象的链
print(cmd.get_chains("5VLQ"))
```


- 结构比对输出对应的位置和alpha碳原子的距离
```bash
# 先执行结构比对
super 5VLQ and name CA, TTLL2_model and name CA, object=aln_ca

# 同时计算每对残基 Cα 距离
python
import csv
import math

aln = cmd.get_raw_alignment("aln_ca")

rows = []

for pair in aln:
    obj1, idx1 = pair[0]
    obj2, idx2 = pair[1]

    atom1 = cmd.get_model(f"{obj1} and index {idx1}").atom[0]
    atom2 = cmd.get_model(f"{obj2} and index {idx2}").atom[0]

    x1, y1, z1 = atom1.coord
    x2, y2, z2 = atom2.coord

    distance = math.sqrt(
        (x1-x2)**2 +
        (y1-y2)**2 +
        (z1-z2)**2
    )

    rows.append([
        obj1,
        atom1.chain,
        atom1.resi,
        atom1.resn,
        obj2,
        atom2.chain,
        atom2.resi,
        atom2.resn,
        round(distance, 3)
    ])

outfile = "5VLQ_vs_TTLL2_alignment.csv"

with open(outfile, "w", newline="") as f:
    writer = csv.writer(f)

    writer.writerow([
        "Structure_1",
        "Chain_1",
        "Residue_ID_1",
        "Residue_Name_1",
        "Structure_2",
        "Chain_2",
        "Residue_ID_2",
        "Residue_Name_2",
        "CA_distance_Angstrom"
    ])

    writer.writerows(rows)

print(f"Saved {len(rows)} aligned residue pairs")
print(f"Output file: {outfile}")

python end
```

```bash
# 最终你可以直接在 Excel 里筛：寻找结构高度保守的残基
CA_distance_Angstrom < 2

```
注意：`super 5VLQ, TTLL2_model` 最终是 `1141 atoms aligned`。
`5VLQ_vs_TTLL2_alignment.csv`是残基级别的 Cα 对应关系，因此行数不会是 1141，而通常只有几百行。这其实更适合你后续做 5VLQ → TTLL2 氨基酸位点映射。

### 显示PDB下载的结构

```bash
load 2HKA.cif, NPC2
hide everything
show cartoon, polymer.protein
color cyan, polymer.protein

# 显示配体（需根据结构实际配体编号确认）
show sticks, organic
color yellow, organic

# 显示与配体接近的蛋白残基
select pocket, byres (polymer.protein within 5 of organic)
show sticks, pocket
```

### PDB结构中配体显示
可以使用PDB [3QNT](https://www.rcsb.org/structure/3QNT)结构为例：

```bash
# 显示非蛋白分子
hide everything
show cartoon, polymer.protein
color gray80, polymer.protein

select ligands, organic
show sticks, ligands
color atomic, ligands

select ions, inorganic
show spheres, ions

hide everything, solvent
```
- 命令含义
```bash
选择器	含义
polymer.protein	蛋白质
polymer.nucleic	DNA 和 RNA
organic	非聚合物有机分子
inorganic	非聚合物无机组分，如金属离子
solvent	水等溶剂分子
hetatm	PDB 中以 HETATM 记录的原子
not polymer	所有非聚合物组分
resn ATP	指定残基名称为 ATP 的分子
```

```bash
# 查看包含哪些其他分子
stored.ligands = set()

iterate (not polymer and not solvent), stored.ligands.add((resn, chain, resi))

print(sorted(stored.ligands))
```

- 常见小分子
```bash
PDB CCD ID	分子名称	分子式
ATP	Adenosine triphosphate（三磷酸腺苷）	C₁₀H₁₆N₅O₁₃P₃
MG	Magnesium ion（镁离子）	Mg²⁺
GOL	Glycerol（甘油）	C₃H₈O₃
ZN	Zinc ion（锌离子）	Zn²⁺
ADP	Adenosine diphosphate（二磷酸腺苷）	C₁₀H₁₅N₅O₁₀P₂
HOH	Water（水）	H₂O
SO4	Sulfate（硫酸根）	SO₄²⁻
NAG	N-acetylglucosamine（N-乙酰葡萄糖胺）	C₈H₁₅NO₆
HEM	Heme（血红素）	C₃₄H₃₂FeN₄O₄
EDO	Ethylene glycol（乙二醇）	C₂H₆O₂
```


- 输出配体名称
```bash
# ligand_info.py

from pymol import cmd
import urllib.request
import json
import csv


def ligand_info(selection="all", output="ligand_info.csv"):

    residues = set()

    cmd.iterate(
        f"({selection}) and not polymer and not solvent",
        "residues.add((model, resn, chain, resi))",
        space={"residues": residues}
    )

    if not residues:
        print("No non-polymer components found.")
        return

    cache = {}
    results = []

    for model, resn, chain, resi in sorted(residues):

        if resn not in cache:

            url = (
                "https://data.rcsb.org/rest/v1/core/"
                f"chemcomp/{resn}"
            )

            try:
                with urllib.request.urlopen(
                    url, timeout=15
                ) as response:
                    data = json.load(response)

                chem = data.get("chem_comp", {})
                desc = data.get(
                    "rcsb_chem_comp_descriptor", {}
                )

                cache[resn] = {
                    "Name": chem.get("name", ""),
                    "Formula": chem.get("formula", ""),
                    "Molecular_weight": chem.get(
                        "formula_weight", ""
                    ),
                    "SMILES": desc.get("SMILES", ""),
                    "InChIKey": desc.get("InChIKey", "")
                }

            except Exception as e:

                print(f"Failed to query {resn}: {e}")

                cache[resn] = {
                    "Name": "",
                    "Formula": "",
                    "Molecular_weight": "",
                    "SMILES": "",
                    "InChIKey": ""
                }

        record = {
            "Object": model,
            "CCD_ID": resn,
            "Chain": chain,
            "Residue": resi,
            **cache[resn],
            "URL": f"https://www.rcsb.org/ligand/{resn}"
        }

        results.append(record)

        print("-" * 60)
        print(f"Object:  {model}")
        print(f"CCD ID:  {resn}")
        print(f"Chain:   {chain}")
        print(f"Residue: {resi}")
        print(f"Name:    {record['Name']}")
        print(f"Formula: {record['Formula']}")
        print(f"MW:      {record['Molecular_weight']}")
        print(f"SMILES:  {record['SMILES']}")

    with open(
        output, "w", newline="", encoding="utf-8-sig"
    ) as f:

        writer = csv.DictWriter(
            f, fieldnames=list(results[0].keys())
        )

        writer.writeheader()
        writer.writerows(results)

    print(f"\nResults saved to: {output}")


cmd.extend("ligand_info", ligand_info)
```

```bash
# 在pymol中导入函数
run ligand_info.py
# 查看所有的结构
ligand_info
# 查看指定的结构
ligand_info 6VZU

# 指定输出CSV文件
ligand_info all, ligands.csv
```

- 聚焦小分析
```bash

hide everything

# 蛋白质结构
show cartoon, polymer.protein
color gray80, polymer.protein
set cartoon_transparency, 0.2

# 选择两个NAG分子
select NAG1, resn NAG and chain A and resi 1
select NAG2, resn NAG and chain A and resi 2
select NAG_all, NAG1 or NAG2

# 显示小分子
show sticks, NAG_all
color yellow, NAG1
color cyan, NAG2

# 氧原子和氮原子着色
color red, NAG_all and elem O
color blue, NAG_all and elem N

# 标记小分子
label (NAG1 and name C1), "NAG-1 (C8H15NO6)"
label (NAG2 and name C1), "NAG-2 (C8H15NO6)"

# 设置标签样式
set label_size, 20
set label_color, black
set label_outline_color, white
set label_position, (1.5, 1.5, 1.5)

# 设置显示效果
set stick_radius, 0.2
set orthoscopic, on
bg_color white

# 聚焦小分子
zoom NAG_all, 10

deselect

```

- 判断 NAG 是否属于蛋白质糖基化修饰
这一点值得特别关注。 PDB 中的 NAG 不一定是游离的小分子配体，也可能是蛋白质 N-连接糖基化修饰的一部分。
可以通过以下命令查看 NAG 是否靠近天冬酰胺（ASN）的侧链氮原子 ND2：
```bash
select glyco_asn, byres ((polymer.protein and resn ASN and name ND2) within 2.0 of (NAG_all and name C1))

show sticks, glyco_asn
color green, glyco_asn

label (glyco_asn and name CA), "%s%s" % (resn, resi)

distance glyco_bond, (glyco_asn and name ND2), (NAG_all and name C1), 2.0
```
