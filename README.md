<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>8th Grade ELA Boot Camp</title>
<style>
:root {
  --dark:#3b2417;
  --dark2:#26150d;
  --brown:#5a3825;
  --cream:#fff8ec;
  --beige:#f3e2c5;
  --lightGreen:#b8cf8f;
  --green:#6f963f;
  --orange:#f47b00;
  --lightOrange:#f7bd78;
  --gold:#d9a441;
  --line:#d6b98f;
  --shadow:0 18px 42px rgba(28,12,3,.35);
}
*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family: Georgia, "Times New Roman", serif;
  color:var(--dark);
  background:
    radial-gradient(circle at 8% 12%, rgba(247,189,120,.18), transparent 26%),
    radial-gradient(circle at 92% 88%, rgba(184,207,143,.17), transparent 25%),
    linear-gradient(135deg,var(--dark),var(--dark2));
  user-select:none;
  overflow:hidden;
}
body:before{
  content:"";
  position:fixed;inset:0;
  background-image:radial-gradient(circle,rgba(255,255,255,.16) 1px,transparent 1px);
  background-size:28px 28px;
  animation:bgMove 18s linear infinite;
  pointer-events:none;
}
@keyframes bgMove{to{background-position:130px 90px}}
.screen{display:none;height:92vh;width:100vw;padding:20px;position:relative;z-index:1}
.active{display:flex}
#start{align-items:center;justify-content:center}
.startCard{
  width:min(1120px,96vw);
  min-height:610px;
  border-radius:28px;
  background:linear-gradient(135deg,#fffaf0,#f9e5c7);
  box-shadow:var(--shadow);
  border:3px solid rgba(247,189,120,.9);
  overflow:hidden;
  display:grid;
  grid-template-columns:1.1fr .9fr;
}
.startLeft{
  padding:42px;
  background:
    linear-gradient(rgba(59,36,23,.82),rgba(59,36,23,.82)),
    radial-gradient(circle at 20% 20%,var(--lightOrange),transparent 35%);
  color:#fff6df;
}
.badge{
  width:110px;height:110px;border-radius:24px;border:3px solid #f5dbad;
  display:grid;place-items:center;text-align:center;font-weight:bold;
  background:rgba(255,255,255,.08);margin-bottom:22px;
  box-shadow:inset 0 0 0 2px rgba(255,255,255,.15);
}
.startLeft h1{font-size:52px;line-height:1.02;margin:0 0 14px}
.startLeft p{font-size:14px;line-height:1.45}
.quoteBox{
  margin-top:26px;padding:18px 20px;border-left:8px solid var(--gold);
  background:rgba(255,255,255,.12);border-radius:16px;font-style:italic;
}
.startRight{padding:46px;display:flex;flex-direction:column;justify-content:center}
.startRight h2{font-size:34px;margin:0 0 10px}
input{
  width:100%;font-size:16px;padding:16px;border-radius:15px;
  border:2px solid var(--brown);background:white;margin:12px 0;
}
.btn{
  border:0;border-radius:12px;padding:13px 20px;margin:5px;
  font-size:13px;font-weight:700;cursor:pointer;
  background:linear-gradient(#6f963f,#587f2c);color:white;
  box-shadow:0 5px 0 #354c1b;
}
.btn.orange{background:linear-gradient(#ff8b10,#e36c00);box-shadow:0 5px 0 #9b4600}
.btn.brown{background:linear-gradient(#6a432b,#3b2417);box-shadow:0 5px 0 #180b05}
.btn.light{background:linear-gradient(#f8cf91,#f47b00);color:var(--dark);box-shadow:0 5px 0 #ad5600}
#game{flex-direction:column;padding:14px 16px 72px}
.topbar{
  height:70px;display:grid;grid-template-columns:1.1fr .8fr 320px;gap:18px;align-items:center;
  color:#fff2dd;padding:0 6px;
}
.brand{display:flex;align-items:center;gap:18px}
.smallBadge{
  width:92px;height:92px;border-radius:22px;border:3px solid #f3d79d;
  display:grid;place-items:center;text-align:center;font-size:13px;font-weight:700;
  background:rgba(255,255,255,.08);line-height:1.1;
}
.brand h1{font-size:40px;margin:0 0 4px}
.brand p{font-size:14px;margin:0;color:#ffe7b4;font-style:italic}
.topQuote{font-size:16px;line-height:1.25;font-style:italic;text-align:center}
.progressCard{
  background:#fff8ec;border-radius:16px;padding:12px 18px;text-align:center;
  box-shadow:0 8px 20px rgba(0,0,0,.25);color:var(--dark);font-size:17px;
}
.progressShell{height:24px;border:2px solid #e7cda7;border-radius:999px;background:#f8e8cf;overflow:hidden;margin:8px 0}
#fill{height:100%;width:0;background:linear-gradient(90deg,var(--orange),#ff9c28);border-radius:999px;transition:.35s}
.examWrap{display:grid;grid-template-columns:1.02fr 1.18fr;gap:6px;min-height:0;flex:1}
.pane{
  background:rgba(255,248,236,.97);
  border:2px solid rgba(255,255,255,.8);
  box-shadow:var(--shadow);
  border-radius:18px;
  min-height:0;
  overflow:hidden;
}
.readPane{display:flex;flex-direction:column}
.passageHeader{
  display:flex;align-items:center;gap:14px;padding:16px;
  background:linear-gradient(90deg,#ffe1a8,#fff0d4);
  border-bottom:1px solid #e4c49a;
}
.bookIcon{
  width:64px;height:64px;border-radius:10px;
  display:grid;place-items:center;font-size:34px;
  background:linear-gradient(#ff8d11,#f46f00);color:white;flex:none;
}
#title{font-size:14px;margin:0;line-height:1.25}
#std{display:none}
.passage{
  padding:12px 14px 18px;
  overflow:auto;
  height:100%;
  font-family:Arial, Helvetica, sans-serif;
  font-size:13px;
  line-height:1.25;
}
.textBlock{
  background:#fffefa;
  border-left:9px solid var(--orange);
  border-radius:12px;
  padding:15px 17px;
  margin:0 0 18px;
  box-shadow:0 4px 14px rgba(80,48,25,.10);
}
.textBlock h2{font-family:Georgia,serif;margin:0 0 10px;font-size:14px}
.textBlock.story{border-left-color:var(--orange)}
.textBlock.poem{
  border-left-color:var(--green);
  background:linear-gradient(180deg,#f8fff1,#fffaf0);
  box-shadow:0 0 0 2px rgba(111,150,63,.18),0 5px 16px rgba(80,48,25,.12);
}
.poemLabel{
  display:inline-block;background:var(--green);color:white;
  padding:6px 12px;border-radius:999px;margin-bottom:10px;
  font-family:Georgia,serif;font-weight:bold;
}
.poemText{
  white-space:pre-wrap;
  font-family:"Times New Roman", Georgia, serif;
  font-size:13px;
  line-height:1.45;
  padding-left:22px;
  border-left:3px solid rgba(111,150,63,.35);
}
.proseText{white-space:pre-wrap}
.questionPane{padding:14px;display:flex;flex-direction:column;overflow:auto}
.choose{font-size:16px;font-weight:700;margin:0 0 14px}
.leafDots{margin-bottom:28px;display:flex;flex-wrap:wrap;gap:6px}
.leaf{
  width:34px;height:30px;border-radius:60% 0 60% 50%;
  background:linear-gradient(#88ad55,#557a2e);
  color:white;display:grid;place-items:center;
  transform:rotate(-20deg);font-weight:bold;cursor:pointer;font-size:14px;
}
.leaf span{transform:rotate(20deg)}
.leaf.current{background:linear-gradient(#ff981d,#ed6f00);box-shadow:0 0 0 4px rgba(244,123,0,.24)}
.leaf.answered{filter:saturate(1.25);}
.questionCard{
  position:relative;
  background:rgba(255,255,255,.88);
  border-radius:22px;padding:14px 16px;
  box-shadow:0 8px 25px rgba(75,43,20,.16);
  min-height:360px;
  overflow:hidden;
}
.questionCard:after{
  content:"🦅";position:absolute;left:32px;bottom:8px;font-size:90px;opacity:.16;
}
.passageTag{
  display:inline-block;background:linear-gradient(#ff8b10,#e36c00);
  color:white;padding:9px 16px;border-radius:9px;font-weight:bold;margin-bottom:18px;
}
#qnum{font-size:0;margin:0}
#type{display:none}
#qtext{font-size:16px;line-height:1.25;margin:4px 0 18px}
.option{
  display:flex;align-items:center;gap:18px;width:100%;
  text-align:left;margin:8px 0;padding:9px 12px;
  border:2px solid #d4b78c;border-radius:14px;
  background:white;font-size:12px;cursor:pointer;
  transition:.18s;position:relative;z-index:1;
}
.option:hover,.option.selected{background:#f7fcef;border-color:var(--green);transform:translateX(4px)}
.letter{
  width:34px;height:34px;border-radius:50%;
  display:grid;place-items:center;flex:none;
  background:var(--dark);color:white;font-weight:bold;
}
.toolHint{display:none}
.bottomNav{
  position:fixed;left:0;right:0;bottom:0;height:62px;
  display:grid;grid-template-columns:160px 1fr 170px 170px 220px 90px;gap:10px;
  align-items:center;padding:7px 16px;
  background:rgba(59,36,23,.88);z-index:10;
}
.goto{color:white;text-align:center;font-weight:bold}
select{font-size:13px;padding:10px 28px;border-radius:10px;border:0}
.tile{background:#fff4dd;border:2px solid #d1ad7b;border-radius:13px;padding:12px;margin:8px;cursor:grab;font-size:16px}
.drop{min-height:56px;background:#f8f1e6;border:2px dashed var(--green);border-radius:12px;padding:10px;margin-top:6px}
.drag{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.cert{
  background:linear-gradient(135deg,#fff7d6,#f2c85b,#fff1a8);
  border:10px double #8a5c13;text-align:center;border-radius:20px;padding:30px;
}
.resultCard{width:min(900px,92vw);margin:auto;background:#fff8ec;border-radius:25px;padding:30px;box-shadow:var(--shadow)}
@media(max-width:950px){
  body{overflow:auto}
  .screen{height:auto;min-height:92vh}
  .startCard,.examWrap,.topbar{grid-template-columns:1fr}
  .topbar{height:auto}
  #game{padding-bottom:92px}
  .bottomNav{grid-template-columns:1fr 1fr 1fr;height:auto;position:sticky}
}
@media print{.noprint,.bottomNav{display:none} body{background:white;overflow:auto}}
</style>

<style>
.questionPane{
overflow-y:auto !important;
}
.questionCard{
overflow-y:auto !important;
max-height:68vh !important;
}
.option{
line-height:1.15 !important;
}
body{
zoom:0.88;
}
</style>

</head>
<body oncopy="return false" oncut="return false" onpaste="return false" oncontextmenu="return false">
<section id="start" class="screen active">
  <div class="startCard">
    <div class="startLeft">
      <div class="badge">8TH GRADE<br>ELA<br>BOOT CAMP</div>
      <h1>8th Grade ELA Boot Camp</h1>
      <p><b>You’ve got this!</b> Read closely, think deeply, and choose the answer that has the strongest evidence.</p>
      <div class="quoteBox">“The beautiful thing about learning is that no one can take it away from you.”<br><b>— B.B. King</b></div>
      <p>Score <b>75% or higher</b> to earn your golden certificate.</p>
    </div>
    <div class="startRight">
      <h2>Enter Your Name</h2>
      <p>This practice game is designed to feel like the EOG. You can move back and forward, track progress, and review before submitting.</p>
      <input id="name" placeholder="First and Last Name">
      <p id="err" style="color:#a33;font-weight:bold"></p>
      <button class="btn orange" onclick="startGame()">Start Game</button>
    </div>
  </div>
</section>

<section id="game" class="screen">
  <div class="topbar">
    <div class="brand">
      <div class="smallBadge">8TH GRADE<br>ELA</div>
      <div><h1>8th Grade ELA Boot Camp</h1><p>You’ve got this! Keep going, keep growing! 🌿</p></div>
    </div>
    <div class="topQuote">“The beautiful thing about learning<br>is that no one can take it away from you.”<br>— B.B. King</div>
    <div class="progressCard">
      <div>Your Progress</div>
      <div class="progressShell"><div id="fill"></div></div>
      <div id="progressText">0 of 24</div>
    </div>
  </div>

  <div class="examWrap">
    <div class="pane readPane">
      <div class="passageHeader">
        <div class="bookIcon">📖</div>
        <h2 id="title"></h2>
      </div>
      <span id="std"></span>
      <div id="passage" class="passage"></div>
    </div>

    <div class="pane questionPane">
      <p class="choose">Choose a Question</p>
      <div id="dots" class="leafDots"></div>
      <div class="questionCard">
        <h2 id="qnum"></h2>
        <span id="type"></span>
        <span id="passageTag" class="passageTag"></span>
        <p id="qtext"></p>
        <div id="answers"></div>
        <p class="toolHint"><b>Think:</b> Analyze, compare, justify, and evaluate the strongest answer.</p>
      </div>
    </div>
  </div>

  <div class="bottomNav noprint">
    <button class="btn" onclick="show('start')">🏠 Home</button>
    <div></div>
    <button class="btn light" onclick="prevQ()">← Back</button>
    <div class="goto">Go to Question<br><select id="jump" onchange="jumpQ(this.value)"></select></div>
    <button class="btn orange" onclick="nextQ()">Forward →</button>
    <button class="btn" onclick="submitGame()">📊 Submit</button>
  </div>
</section>

<section id="result" class="screen">
  <div id="resultCard" class="resultCard"></div>
</section>

<script>
const P={"info": "A Bird of Bad Moral Character\nLion, chicken, dog, peacock, donkey. What comes to mind for each of these animals?\nPerhaps power, fear, loyalty, pride, stubbornness? Animals are powerful symbols in all\ncultures, and many countries use an animal to represent their nation.\nIn 1782, the United States\u2019 Congress chose the bald eagle as the symbol of the new\nnation, but they made the wrong choice. Even the great Benjamin Franklin criticized their\nchoice. In a letter to his daughter, Franklin wrote, \u201cI wish that the bald eagle had not been\nchosen as the representative of our country\u037e he is a bird of bad moral character.\u201d\nFranklin wrote that the eagle \u201cdoes not get his living honestly.\u201d He points out in his letter\nthat bald eagles are bullies who steal more than they hunt. They often snatch fish from\nother birds such as hawks and osprey:\nYou may have seen him perched on some dead tree, where, too lazy to fish for\nhimself, he watches the labor of the fishing-hawk\u037e and, when that diligent bird has at\nlength taken a fish . . . the bald eagle pursues him, and takes it from him.\nBald eagles are at the top of the food chain. However, they take advantage of the work\nof smaller birds, rather than relying on their own strength and skills.\nFranklin even called the bird \u201ca rank coward\u201d and said that \u201cthe little kingbird, not bigger\nthan a sparrow, attacks [the eagle] boldly and drives him out of the district.\u201d Along with\nbeing chased about by such a tiny bird, bald eagles prefer an easy living. While they are\nbirds of prey, they take advantage of any opportunity, including eating dead or dying fish\nnear the surface of the water. The bird approaches its prey in a shallow glide and simply\nsnatches it from the surface. Eagles have also been known to visit garbage dumps for a\nmeal, their stately white heads marred with filth from the trash. This isn\u2019t bravery at all.\nThese facts speak poorly of the eagle as a symbol of our country. They suggest that we,\nlike bald eagles, perch at the top of the food chain, steal food, and bully others to stay\nalive. We need to consider what kind of image the bald eagle lends to our country.\nThe Bald Eagle: A Point of National Pride\nThe bald eagle: a majestic, regal bird to represent a proud, fledgling nation. On June 20,\n \n8th Boot Camp Day 5\n\n1782, the Congress declared the bald eagle to be the symbol of the United States. This bird\nnow graces the Great Seal of the United States, which shows a mature bald eagle with its\nwings spread wide. In his beak he carries a scroll inscribed with the motto E pluribus unum\n(\u201cOne out of many\u201d). The bird also appears on the seals of states and government\ndepartments and branches, money, and postage stamps.\nBecause of its appearance and behavior, this majestic bird is an inspirational national\nsymbol. Although the name might not sound flattering, bald eagles\u2019 heads are not \u201cbald\u201d:\nrather, they are covered with gleaming, pure-white feathers that develop at about age five.\nThe birds are huge, with wings spanning up to 8 feet. They can weigh as much as 14 pounds.\nOnce paired, bald eagles display amazing loyalty, remaining together until one dies. Eagles\nlive near bodies of water: lakes, rivers, marshes, and oceans. Both males and females are\ngreat parents, sharing nesting duties during their 35-day incubation period. They are powerful\nfliers and can be seen soaring in blue skies at great heights, so it also represents two\nimportant American ideals: freedom and independence.\nHistory has also proven that the eagle was, and still is, a perfect choice. Just as it prefers\nphysical heights in the skies and mountains, the eagle sits perfectly at the top of its food\nchain: it has no natural predators. However, because of this, it is also affected greatly by\npoisonous chemicals in the environment. Chemicals had left the bald eagle population in\ndanger, and the birds had nearly disap\u200bpeared from the lower 48 states by 1963. By 1973, the\nbird was placed on the Federal List of Endan\u200bgered and Threatened Wildlife and Plants.\nHowever, the bald eagle made a dramatic recovery and was removed from the list in 2007.\nAs a result, in 2011, Congress named June 20 \u201cAmerican Eagle Day.\u201d\nAlthough some might believe this bird is not the best choice for a national symbol, the bald\neagle represents majesty, loyalty, and a hardy spirit. The Founding Fathers made the perfect\nchoice when they selected this regal, powerful bird as the symbol for the United States.\n \n8th Boot Camp Day 5\n", "story": "The Battle of Saturday Morn\n\u201cMaya, I don\u2019t know how to make this more clear for you: either clean up this pigsty you\ncall a room or cancel your plans with Ciara.\u201d\n\u201cBut, Mom!\u201d\n\u201cBut, nothing. You heard me!\u201d\nThe door shut swiftly and firmly in my face, and I heard my mom\u2019s quick footsteps\nretreating down the hallway. Once again, we had engaged in our weekly battle of wills.\nWe just could not see eye to eye on anything, but my room was a particular bone of\ncontention between us. I thought my beautiful haven could not be improved upon in the\nslightest, while my mother thought that it needed a complete gutting.\n \n8th Boot Camp Day 5\n\n5\n6\n7\n8\n9\n10\n11\n12\n13\n14\n15\n16\n17\n18\nMy eyes wandered over the landscape of my beloved abode: a mountain of laundry, an\noasis of art supplies, and a pool of sheets and blankets that had fallen from my bed. I\nsimply could not fathom the exact nature of my mother\u2019s problem. After all, I am thirteen,\nand this was my haven, my cozy corner, which I should be allowed to keep exactly as I\nwanted.\nI wilted face-down on my stripped bed, consumed by the utter hopelessness of my bleak\nfuture. It appeared that I would not be hanging out at Ciara\u2019s any time in the near future,\nat least, according to the military policewoman downstairs who claimed to be my\nmother. This was a travesty of justice, a crime against humanity\u2014it was just plain unfair.\nI flipped over on my back and glared up at my ceiling, where I happened to notice a few\ncobwebs hanging in the corners, but who cares about a few little cobwebs. Truth be told,\nI actually cared about those icky cobwebs. Last week, I\u2019d unearthed a giant spider under\nmy rain boots and found a smelly peanut butter and jelly sandwich in my sweater drawer.\nContrary to what my mother believed, I wasn\u2019t crazy about living in chaos. I preferred my\nroom when it was sparkling, uncontaminated by clutter, bugs, and just plain dirt. The core\nof the problem is that I despise the futility of cleaning. You organize and fold the piles of\nclothes, you toss the trash and vacuum the floors, and you gather the papers strewn\naround the room and stack them on the desk. But in a few short days, it starts all over\nagain, every single week, every single Saturday. I bounced angrily on my mattress,\ncausing the headboard to smack against the wall in a very satisfying way, so satisfying\nthat I repeated bouncing several times.\nSeconds later, my door swung open, revealing my older sister, Lily, whose sour\nexpression could have frightened fish.\n\u201cJust what do you think you are doing?\u201d she asked angrily. \u201cMy whole bedroom is\nshaking like an earthquake hit it, and I am trying to finish an essay.\u201d\n\u201cWhy couldn\u2019t you be playing video games or texting your friends like everyone else your\nage? I am soooo sorry my bedroom is next to yours,\u201d I said sarcastically. In case I have\nnot mentioned it before, my older sister is irreproachable. Her room is spotless, and she\ncompletes her homework on Saturday morning just to get it out of the way.\nLily lowered her eyes and spoke in a tone that suggested she was revealing one of the\ngreat mysteries of our era. \u201cLook, Maya, it\u2019s the same thing every single week. Just\nclean up your room, and you can go to Ciara\u2019s house. What\u2019s the big deal?\u201d she asked\nwith special emphasis.\n\u201cThe big deal? It drives me crazy. I clean the room, and then it gets messy, and I have to\nclean it again. It is a never-ending cycle,\u201d I whined.\n\u201cYou sound like Sisyphus,\u201d Lily said with a smug look on her face.\n\u201cSisy-who?\u201d I asked rolling my eyes.\n\u201cSisyphus. You will learn about him when you study Greek mythology later this year. He\nwas a nefarious and selfish Greek king who was up to no good. The Greek gods\nbecame furious with him and decided that he must be banished to Tartarus. Basically,\nhis punishment was to push an absolutely enormous rock up a hill . He would get to the\npeak and then the rock would roll back down the mountain. Sisyphus was forced to keep\nrolling it up the same hill for eternity.\u201d\n\u201cSo what are you saying, Lily? I am nefarious? Or just selfish?\u201d I pouted.\n\u201cNo, Maya, I am saying you probably should just clean your room.\u201d\n \n8th Boot Camp Day 5\n\n19 With that, she whirled around and glided out the door. Big sisters were so incredibly\nmaddening. They were almost more detestable than cleaning a room, if that is possible.\nI sighed, picked up a soiled shirt, and lobbed it into the hamper across the room.\nA Long, Steep Ascent\nUnlike a blank slate,\nWe are born with rich marks upon our souls.\nWe wear as badges our strengths,\nWe carry the burden of our inborn limitations.\n5 Our journey is weighted with both these medals and marks,\nAnd so we begin the long, trailing road.\nIt is steep and dusty, and marred with vast imperfections.\nAt times, the boulders that block our path\nSeem almost impenetrable,\n10 At others, the climb is fair and tranquil,\nOur feet seem to fly up this road.\nAnd with great hope and determination,\nOur bodies make this interminable climb,\nHigher and higher with our gaze fixed on the peak.\n15 Yet, sometimes we pause\u2026\nWe pause\u2026\nWe pause\u2026\nAnd let our eyes rest on the vista around us.\nAnd our hearts sing with joy.", "oranges": "Oranges\nBy Gary Soto\n\nThe first time I walked\nWith a girl, I was twelve,\nCold, and weighted down\nWith two oranges in my jacket.\n\nDecember. Frost cracking\nBeneath my steps, my breath\nBefore me, then gone,\nAs I walked toward\nHer house, the one whose\nPorch light burned yellow\nNight and day, in any weather.\n\nA dog barked at me, until\nShe came out pulling\nAt her gloves, face bright\nWith rouge. I smiled,\nTouched her shoulder, and led\nHer down the street, across\nA used car lot and a line\nOf newly planted trees,\nUntil we were breathing\nBefore a drugstore. We\nEntered, the tiny bell\nBringing a saleslady\nDown a narrow aisle of goods.\n\nI turned to the candies\nTiered like bleachers,\nAnd asked what she wanted \u2014\nLight in her eyes, a smile\nStarting at the corners\nOf her mouth. I fingered\nA nickel in my pocket,\nAnd when she lifted a chocolate\nThat cost a dime,\nI didn\u2019t say anything.\n\nI took the nickel from\nMy pocket, then an orange,\nAnd set them quietly on\nThe counter. When I looked up,\nThe lady\u2019s eyes met mine,\nAnd held them, knowing\nVery well what it was all\nAbout.\n\nOutside,\nA few cars hissing past,\nFog hanging like old\nCoats between the trees.\nI took my girl\u2019s hand\nin mine for two blocks,\nThen released it to let\nHer unwrap the chocolate.\n\nI peeled my orange\nThat was so bright against\nThe gray of December\nThat, from some distance,\nSomeone might have thought\nI was making a fire in my hands."}, T={"info": "Text 1: Bald Eagle Paired Texts", "story": "Text 2: Saturday Morn / Long, Steep Ascent", "oranges": "Text 3: Oranges"}, Q=[{"text": "Which evaluation best explains how the first author builds the claim that the bald eagle is a poor national symbol?", "options": ["By relying on Franklin\u2019s authority and negative behavioral details to challenge the symbol\u2019s moral meaning", "By listing random facts with no clear connection", "By praising the eagle before changing his position", "By proving the eagle is physically weak"], "answer": 0, "p": "info", "std": "RI.8.2", "type": "MC"}, {"text": "Which judgment best explains how the second author\u2019s conclusion is developed across the text?", "options": ["The author connects national images, traits, survival, and recovery to argue that the eagle is a fitting symbol", "The author mainly lists places where eagles live", "The author claims Franklin was correct", "The author focuses only on the Great Seal"], "answer": 0, "p": "info", "std": "RI.8.2", "type": "MC"}, {"text": "How does the opening sentence about animal symbols shape the first author\u2019s argument?", "options": ["It frames animals as cultural symbols so readers can judge whether the eagle sends the right national message", "It distracts readers with unrelated animals", "It proves the eagle is not an animal", "It shows all countries choose birds"], "answer": 0, "p": "info", "std": "RI.8.5", "type": "MC"}, {"text": "Which analysis best explains the connection among Franklin\u2019s quote, eagle behavior, and the author\u2019s final warning?", "options": ["The quote introduces the criticism, the behavior provides evidence, and the ending connects that evidence to national image", "The quote is decorative only", "The behavior disproves Franklin", "The ending changes topics"], "answer": 0, "p": "info", "std": "RI.8.3", "type": "MC"}, {"text": "Which sentence best reveals the author\u2019s purpose and why?", "options": ["'We need to consider what kind of image the bald eagle lends to our country' because it directly asks readers to reconsider the symbol", "'The bird approaches its prey...' because it only gives a fact", "'Animals are powerful symbols...' because it is about all cultures", "'Bald eagles are at the top...' because it is scientific"], "answer": 0, "p": "info", "std": "RI.8.6", "type": "MC"}, {"text": "Which evidence most strongly supports the inference that the author wants readers to see the eagle as undignified?", "options": ["'their stately white heads marred with filth from the trash'", "'birds of prey'", "'shallow glide'", "'top of the food chain'"], "answer": 0, "p": "info", "std": "RI.8.1", "type": "MC"}, {"text": "Which evidence best supports the claim that the eagle represents a 'hardy spirit'?", "options": ["The paragraph and data about near disappearance, protection, recovery, and removal from the endangered list", "Its large wingspan only", "Its white head only", "Its placement on stamps only"], "answer": 0, "p": "info", "std": "RI.8.1", "type": "MC"}, {"text": "Which word best matches the proud tone created by 'majestic' and 'regal'?", "options": ["stately", "fancy", "massive", "ordinary"], "answer": 0, "p": "info", "std": "RI.8.4", "type": "MC"}, {"text": "Which theme is best supported by Maya\u2019s thoughts and actions?", "options": ["Ordinary tasks can feel overwhelming, but a change in perspective can make action possible", "Parents should never set rules", "Sisters always solve problems", "Cleaning is impossible"], "answer": 0, "p": "story", "std": "RL.8.2", "type": "MC"}, {"text": "How does the word 'impenetrable' deepen the poem\u2019s message?", "options": ["It makes the obstacles seem nearly impossible, emphasizing the effort needed to keep climbing", "It means the path is easy", "It suggests the speaker is lost", "It shows the boulders are small"], "answer": 0, "p": "story", "std": "RL.8.4", "type": "MC"}, {"text": "How does the poem\u2019s structure differ from the story\u2019s structure?", "options": ["The poem uses an extended metaphor of a climb, while the story uses realistic scenes and dialogue", "The poem uses flashback only", "The story has no conflict", "The poem has stage directions"], "answer": 0, "p": "story", "std": "RL.8.5", "type": "MC"}, {"text": "How does Maya\u2019s first-person point of view create humor?", "options": ["Maya exaggerates her suffering while readers can see she partly agrees her room is a problem", "Readers know only the mother\u2019s thoughts", "Lily narrates the conflict", "The point of view is objective"], "answer": 0, "p": "story", "std": "RL.8.6", "type": "MC"}, {"text": "Which statement best analyzes Maya\u2019s internal conflict?", "options": ["She wants a clean room and freedom to visit Ciara, but she hates the repeated work required", "She wants Lily to clean for her", "She wants more homework", "She wants to be Sisyphus"], "answer": 0, "p": "story", "std": "RL.8.2", "type": "MC"}, {"text": "How does dramatic irony create humor in the story?", "options": ["Readers know Maya dislikes the mess even while she argues against cleaning it", "Readers know Maya has no sister", "Readers know the mother is wrong", "Readers know Ciara is coming over"], "answer": 0, "p": "story", "std": "RL.8.6", "type": "MC"}, {"text": "What does 'bone of contention' mean in context?", "options": ["source of disagreement", "point of clarity", "place of rest", "symbol of achievement"], "answer": 0, "p": "story", "std": "RL.8.4", "type": "MC"}, {"text": "How does Lily influence Maya\u2019s development?", "options": ["Lily\u2019s Sisyphus comparison helps Maya recognize the cycle is not worth fighting, so Maya begins the task", "Lily cleans the room", "Lily cancels Ciara", "Lily agrees with Maya completely"], "answer": 0, "p": "story", "std": "RL.8.3", "type": "MC"}, {"text": "Which interpretation best explains the symbolic role of the orange at the end of the poem?", "options": ["The orange becomes a symbol of warmth and emotional connection in an otherwise cold setting", "The orange mainly emphasizes the speaker’s hunger during winter", "The orange represents the speaker’s embarrassment about money", "The orange serves only as a realistic detail from the boy’s pocket"], "answer": 0, "p": "oranges", "std": "RL.8.2", "type": "MC"}, {"text": "Which evidence best supports the idea that the saleslady understands the speaker\u2019s unspoken problem?", "options": ["'The lady\u2019s eyes met mine, / And held them, knowing / Very well what it was all / About.'", "'A few cars hissing past'", "'Frost cracking / Beneath my steps'", "'A dog barked at me'"], "answer": 0, "p": "oranges", "std": "RL.8.1", "type": "MC"}, {"text": "Select TWO details that work together to contrast coldness with warmth.", "options": ["'December. Frost cracking'", "'making a fire in my hands'", "'Porch light burned yellow'", "'Fog hanging like old / Coats between the trees'", "'Light in her eyes, a smile'"], "answer": [0, 1], "p": "oranges", "std": "RL.8.4", "type": "MS"}, {"text": "Which analysis best explains how the poet\u2019s structure affects meaning?", "options": ["The poem progresses from uncertainty to confidence, ending with imagery that reflects emotional warmth", "The poem shifts from excitement to disappointment as the speaker realizes love is impossible", "The poem develops through disconnected memories that emphasize confusion", "The poem focuses mostly on describing the physical setting around the drugstore"], "answer": 0, "p": "oranges", "std": "RL.8.5", "type": "MC"}, {"text": "Drag each detail to the correct meaning.", "options": ["two oranges in my jacket", "nickel and orange on counter", "fire in my hands"], "answer": ["preparation and nervous hope", "quiet sacrifice/generosity", "warmth and emotional transformation"], "p": "oranges", "std": "RL.8.3", "type": "DD"}, {"text": "Which statement best evaluates the speaker\u2019s character?", "options": ["He is shy but thoughtful, quietly finding a way to give the girl what she wants", "He is impulsive and reckless, acting without considering the consequences", "He is frustrated by his lack of money and becomes resentful", "He is mainly concerned with impressing others and appearing mature"], "answer": 0, "p": "oranges", "std": "RL.8.3", "type": "MC"}, {"text": "Select TWO lines that best reveal the speaker\u2019s poverty or limited money.", "options": ["'I fingered / A nickel in my pocket'", "'That cost a dime'", "'I didn’t say anything'", "'set them quietly on / The counter'", "'Someone might have thought / I was making a fire in my hands'"], "answer": [0, 1], "p": "oranges", "std": "RL.8.1", "type": "MS"}, {"text": "Which claim best connects the setting to the poem\u2019s theme?", "options": ["The winter setting highlights how moments of kindness and connection can stand out during difficult times", "The cold setting emphasizes the speaker’s nervousness and uncertainty throughout the interaction", "The imagery of December helps reveal how isolated and self-conscious the speaker feels", "The setting contrasts ordinary surroundings with a moment that becomes emotionally meaningful"], "answer": 0, "p": "oranges", "std": "RL.8.2", "type": "MC"}];
let i=0,name="",A=Array(Q.length).fill(null);

// TRUE ANSWER SHUFFLING
function shuffleArray(arr){
  for(let i=arr.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [arr[i],arr[j]]=[arr[j],arr[i]];
  }
  return arr;
}

Q.forEach(q=>{
  if(q.type==='DD') return;

  let paired=q.options.map((opt,idx)=>({opt,idx}));
  shuffleArray(paired);

  q.options=paired.map(x=>x.opt);

  if(Array.isArray(q.answer)){
    q.answer=q.answer.map(a=>paired.findIndex(x=>x.idx===a));
  } else {
    q.answer=paired.findIndex(x=>x.idx===q.answer);
  }
});

function $(id){return document.getElementById(id)}
function show(s){document.querySelectorAll('.screen').forEach(x=>x.classList.remove('active'));$(s).classList.add('active')}
function startGame(){name=$('name').value.trim();if(!name){$('err').textContent='Please enter your name first.';return}show('game');buildJump();render()}
function cleanPassageText(t){
  return t
    .replace(/\n\s*8th Boot Camp Day 5\s*\n/g,'\n')
    .replace(/\n\s*Page\s+\d+\s+of\s+\d+\s*\n/gi,'\n')
    .replace(/\n\s*(?:5|6|7|8|9|10|11|12|13|14|15|16|17|18)\s*(?=\n)/g,'')
    .replace(/^\s*19\s+With that/m,'With that')
    .replace(/\n{3,}/g,'\n\n')
    .trim();
}
function formatPassage(key){
  let t=cleanPassageText(P[key]);
  if(key==='story'){
    let parts=t.split(/A Long, Steep Ascent\n/);
    let story=parts[0].replace(/^The Battle of Saturday Morn\n?/,'').trim();
    let poem=(parts[1]||'').trim();
    return `<div class="textBlock story"><h2>Story: The Battle of Saturday Morn</h2><div class="proseText">${escapeHtml(story)}</div></div>
            <div class="textBlock poem"><span class="poemLabel">Poem for Comparison</span><h2>A Long, Steep Ascent</h2><div class="poemText">${escapeHtml(poem)}</div></div>`;
  }
  if(key==='info'){
    let parts=t.split(/The Bald Eagle: A Point of National Pride\n/);
    let first=parts[0].replace(/^A Bird of Bad Moral Character\n?/,'').trim();
    let second=(parts[1]||'').trim();
    return `<div class="textBlock story"><h2>Passage 1: A Bird of Bad Moral Character</h2><div class="proseText">${escapeHtml(first)}</div></div>
            <div class="textBlock poem"><span class="poemLabel">Paired Passage</span><h2>The Bald Eagle: A Point of National Pride</h2><div class="proseText">${escapeHtml(second)}</div></div>`;
  }
  return `<div class="textBlock poem"><span class="poemLabel">Text 3: Poem</span><div class="poemText">${escapeHtml(t)}</div></div>`;
}
function escapeHtml(s){return String(s).replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#039;'}[m]))}
function buildJump(){$('jump').innerHTML=Q.map((_,k)=>`<option value="${k}">${k+1}</option>`).join('')}
function render(){
  let q=Q[i];
  $('title').textContent=T[q.p];
  $('passage').innerHTML=formatPassage(q.p);
  $('qnum').textContent='';
  $('passageTag').textContent=q.p==='info'?'Passage 1':q.p==='story'?'Passage 2':'Passage 3';
  $('qtext').textContent=q.text;
  $('jump').value=i;
  let answered=A.filter(x=>x!==null).length;
  $('fill').style.width=(answered/Q.length*100)+'%';
  $('progressText').textContent=answered+' of '+Q.length;
  $('dots').innerHTML=Q.map((_,k)=>`<div class="leaf ${A[k]!==null?'answered':''} ${k===i?'current':''}" onclick="jumpQ(${k})"><span>${k+1}</span></div>`).join('');
  let h='';
  if(q.type==='DD'){
    h='<div class="drag"><div>'+q.options.map((o,k)=>`<div class="tile" draggable="true" ondragstart="drag(event)" id="tile${k}" data-val="${escapeHtml(o)}">${escapeHtml(o)}</div>`).join('')+'</div><div>'+q.answer.map((a,k)=>`<div><b>${escapeHtml(a)}</b><div class="drop" ondragover="event.preventDefault()" ondrop="drop(event,${k})">${(A[i]&&escapeHtml(A[i][k]))||''}</div></div>`).join('')+'</div></div>';
  } else {
    h=q.options.map((o,k)=>`<button class="option ${selected(k)?'selected':''}" onclick="pick(${k})"><span class="letter">${String.fromCharCode(65+k)}</span><span>${escapeHtml(o)}</span></button>`).join('');
  }
  $('answers').innerHTML=h;
}
function selected(k){let v=A[i];return Array.isArray(v)?v.includes(k):v===k}
function pick(k){let q=Q[i];if(q.type==='MS'){let v=Array.isArray(A[i])?[...A[i]]:[];v=v.includes(k)?v.filter(x=>x!==k):[...v,k];A[i]=v}else A[i]=k;render()}
function drag(e){e.dataTransfer.setData('text',e.target.dataset.val)}
function drop(e,k){let v=A[i]||['','',''];v[k]=e.dataTransfer.getData('text');A[i]=v;render()}
function jumpQ(k){i=Number(k);render()}
function nextQ(){if(i<Q.length-1){i++;render()}}
function prevQ(){if(i>0){i--;render()}}
function score(){let s=0;Q.forEach((q,k)=>{let a=A[k];if(q.type==='MS')s+=Array.isArray(a)&&a.slice().sort().join()==q.answer.slice().sort().join()?1:0;else if(q.type==='DD')s+=Array.isArray(a)&&a.join()==q.options.join()?1:0;else s+=a===q.answer?1:0});return s}
function submitGame(){let s=score(),pct=Math.round(s/Q.length*100),pass=pct>=75;show('result');$('resultCard').innerHTML=pass?`<div class="cert"><h1>Golden Certificate of Mastery</h1><h2>${escapeHtml(name)}</h2><p>earned ${pct}% on the ELA EOG Boot Camp Quest.</p><p><b>Created by DWRM Morgan, M.Ed</b></p><button class="btn noprint" onclick="print()">Print Certificate</button></div>`:`<h1>Keep Practicing, ${escapeHtml(name)}</h1><p>You scored ${pct}%. Review the texts and try again to earn your golden certificate.</p><button class="btn orange" onclick="location.reload()">Restart</button>`}
document.addEventListener('keydown',e=>{if(e.ctrlKey&&['c','v','x','a'].includes(e.key.toLowerCase()))e.preventDefault()});
</script>
</body>
</html>
