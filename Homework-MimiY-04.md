## Week 13: FINAL PRESENTATION!
* RESOURCES FROM CLASS:
   - [Data](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/06_data.md)
   - [ml5](https://ml5js.org/)
   - [Teachable Machine](https://teachablemachine.withgoogle.com/)
   - [ChatGPT: It's gotten less amnesic...](https://arstechnica.com/information-technology/2022/12/openai-invites-everyone-to-test-new-ai-powered-chatbot-with-amusing-results/) | [Is a hot dog a sandwich?](https://twitter.com/ibogost/status/1598352968369451009?s=20&t=fNSFL2JdkiGxPxiKiHovnQ) | [Who is Harold Coward?](https://twitter.com/michael_nielsen/status/1598369104166981632?s=20&t=Wyx9n-j-xl3CHdOR5jHeZg)
   - [Uncommented Random Word Generator](https://editor.p5js.org/icm4.0/sketches/wYcuRS4W-) | [Commented Version](https://editor.p5js.org/icm4.0/sketches/W_-JekBRj)
   - [Markov Chain](https://editor.p5js.org/icm4.0/sketches/7HnHdJRC-)
   - [Nostrils-Smile-Eyebrows](https://editor.p5js.org/icm4.0/sketches/y52yEUbMJ)
 
* DO: 
   - Your final presentation! You can take something you did earlier this semester and expand it. You can scratch a new itch. You can make a Frankenstein project by combining earlier code. Remember it is still a 1-week assignment.
   - Prepare a 5 minute presentation to demonstrate what your project does that emphasizes its computational aspects. Ideas for what you can shape your presentation:
      - Big Question to Think About: How did "coding" this project help you understand what you were doing in a different way? 
      - You don't have to explain the whole thing. Pick one algorithm you wrote and deconstruct it for us.
      - If your project is interactive, be prepared to have someone else in the class interact with it to demo what it does. (This includes preparing clear instructions.)
      - If your project is an interactive instrument intended for performance, be prepared to perform a composed piece.
      - If your project can only be demo'd outside of class, please show a short video (< 2 minutes) of the experience. 
      - If your project was a collaboration, explain what part you did.
   - Post documentation in the form of a blog post. Ideally something visual, some written thoughts, and code. How do you feel about WHY you want to use code in your work now compared with the beginning of the semester? If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!). 

#### Homework Links

   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code)
   * Briana Jones -- [Blog Post](https://bingnaa.github.io/portfolio/work02.html), [scattered love](https://editor.p5js.org/bwj224/sketches/sd8eoGlJf)
   * Peter Zhang, Anvay Kantak -- [Blog](https://wp.nyu.edu/peterzhang_itpblog/icm-final-project-karaoke-for-one/), [karaoke for one](let mic;
let recorder;

let reverbslider;
let lowfreqslider;
let highpassslider;
let distortionslider;
let delayslider;

let micvolumeslider;
let songvolumeslider;

let song;
let songvolume;

let recordedsong;
let state = 1;
let count;

function preload() {
  song = loadSound("instrumental1.mp3");

  reverb = new p5.Reverb();
  lowPass = new p5.LowPass();
  highpass = new p5.HighPass();
  distort = new p5.Distortion();
  delay = new p5.Delay();
}

function setup() {
  createCanvas(600, 600);
  background(100, 10, 140);
  frameRate(30);

  mic = new p5.AudioIn();
  //mic.start();
  mic.connect();
  recorder = new p5.SoundRecorder();
  //recorder.setInput(mic);

  fill("white");
  micvolumeslider = createSlider(0, 1, 0.5, 0.01);
  micvolumeslider.position(width / 2, height / 8 - 15);
  micvolumeslider.style("width", "160px");
  text("Mic Volume", width / 4, height / 8);

  reverbslider = createSlider(0, 1, 0, 0.01);
  reverbslider.position(width / 2, (2 * height) / 8 - 15);
  reverbslider.style("width", "160px");
  text("Reverb", width / 4, (2 * height) / 8);

  lowfreqslider = createSlider(10, 22050, 10);
  lowfreqslider.position(width / 2, (3 * height) / 8 - 15);
  lowfreqslider.style("width", "160px");
  text("Lowfreq Filter", width / 4, (3 * height) / 8);

  highpassslider = createSlider(10, 22050, 10);
  highpassslider.position(width / 2, (4 * height) / 8 - 15);
  highpassslider.style("width", "160px");
  text("Highfreq Filter", width / 4, (4 * height) / 8);

  distortionslider = createSlider(0, 1, 0, 0.01);
  distortionslider.position(width / 2, (5 * height) / 8 - 15);
  distortionslider.style("width", "160px");
  text("Distortion", width / 4, (5 * height) / 8);

  delayslider = createSlider(0, 0.5, 0, 0.01);
  delayslider.position(width / 2, (6 * height) / 8 - 15);
  delayslider.style("width", "160px");
  text("Delay", width / 4, (6 * height) / 8);

  // songvolumeslider = createSlider(0, 1, 1, 0.01);
  // songvolumeslider.position(width / 2, (7 * height) / 8 - 15);
  // songvolumeslider.style("width", "160px");
  // text("Song Volume", width / 4, (7 * height) / 8);

  textSize(20);
  textAlign(CENTER);
  text("Press any key to play track!", width / 2, (8 * height) / 8 - 20);
  textSize(25);
  text("Karaoke for One", width / 2, 37);

  reverb.process(mic, 10);
  lowPass.process(mic);
  highpass.process(mic);
  distort.process(mic, 0.1, "2x");
  delay.process(mic, "", 0.5);

  recordedsong = new p5.SoundFile();
}

function draw() {
  reverb.drywet(reverbslider.value());
  lowPass.freq(lowfreqslider.value());
  highpass.freq(highpassslider.value());
  distort.drywet(distortionslider.value());
  delay.delayTime(delayslider.value());

  mic.amp(micvolumeslider.value());
  // song.amp(songvolumeslider.value());

  getLyrics();
}

function keyPressed() {
  userStartAudio();
  count = frameCount;

  //state %=2;
  console.log(state);

  if (state === 1) {
    song.play();
    recorder.record(recordedsong);

    fill("white");

    createCanvas(600, 600);
    background(220, 0, 55);
    textSize(20);
    textAlign(CENTER);
    text("Recording! Press any key to STOP recording.", width / 2, 500);
    micvolumeslider.hide();
    reverbslider.hide();
    lowfreqslider.hide();
    highpassslider.hide();
    distortionslider.hide();
    delayslider.hide();
    songvolumeslider.hide();
    console.log(count);

    state++;
  } else if (state === 2) {
    recorder.stop();
    song.stop();
    mic.disconnect();
    state++;
    createCanvas(600, 600);
    background(0, 160, 111);
    textSize(20);
    textAlign(CENTER);
    text("Press any key to SAVE recording.", width / 2, height / 2);
  } else if (state === 3) {
    save(recordedsong, "i want it that way cover");
    state = 1;
  }
}

function getLyrics() {
  textSize(14);
  if (frameCount === count + 285) text("You are my fire.", width / 2 - 50, 100);

  if (frameCount === count + 420) text("The one desire.", width / 2 + 50, 100);

  if (frameCount === count + 570)
    text("Believe when I say.", width / 2 - 60, 120);

  if (frameCount === count + 720)
    text("I want it that way.", width / 2 + 60, 120);

  if (frameCount === count + 855)
    text("But we are two worlds apart.", width / 2 - 85, 140);

  if (frameCount === count + 1050)
    text("Can't reach to your heart", width / 2 + 85, 140);

  if (frameCount === count + 1200) text("When you say...", width / 2 - 75, 160);

  if (frameCount === count + 1290)
    text("That I want it that way", width / 2 + 75, 160);

  if (frameCount === count + 1410)
    text("[CHORUS] Tell me why ain't nothin' but a heartache", width / 2, 180);

  if (frameCount === count + 1560)
    text("Tell me why, ain't nothin' but a mistake", width / 2, 200);

  if (frameCount === count + 1730)
    text("Tell me why, I never wanna hear you say", width / 2, 220);

  if (frameCount === count + 1890) text("I want it that way", width / 2, 240);

  if (frameCount === count + 2010) text("Am I your fire?", width / 2 - 50, 270);

  if (frameCount === count + 2160) text("Your one desire", width / 2 + 50, 270);

  if (frameCount === count + 2280)
    text("Yes, I know it's too late.", width / 2 - 70, 290);

  if (frameCount === count + 2460)
    text("But I want it that way", width / 2 + 70, 290);

  if (frameCount === count + 2580) text("[CHORUS]", width / 2, 310);

  if (frameCount === count + 3180)
    text("Now I can see that we've fallen apart.", width / 2 - 120, 330);

  if (frameCount === count + 3330)
    text("From the way that it used to be, yeah", width / 2 + 120, 330);

  if (frameCount === count + 3480)
    text("No matter the distance, I want you to know", width / 2 - 120, 350);

  if (frameCount === count + 3600)
    text("That deep down inside of me", width / 2 + 120, 350);

  if (frameCount === count + 3750)
    text("You are my fire.", width / 2 - 50, 370);

  if (frameCount === count + 3900) text("The one desire.", width / 2 + 50, 370);

  if (frameCount === count + 4050)
    text("You are (you are, you are, you are)", width / 2, 390);

  if (frameCount === count + 4290)
    text("Don't wanna hear you say", width / 2, 410);

  if (frameCount === count + 4350)
    text("Ain't nothin' but a heartache", width / 2, 430);

  if (frameCount === count + 4500)
    text(
      "Ain't nothin' but a mistake (don't wanna hear you say)",
      width / 2,
      450
    );

  if (frameCount === count + 4650)
    text("I never wanna hear you say (oh, yeah)", width / 2, 470);

  if (frameCount === count + 4830) text("I want it that way", width / 2, 490);

  if (frameCount === count + 4920) text("[CHORUS]", width / 2, 520);

  if (frameCount === count + 5490) text("[CHORUS]", width / 2, 540);

  if (frameCount === count + 6090)
    text("'Cause I want it that way", width / 2, 560);
}
)
   * Dipika Titus - [Blog](https://www.notion.so/dipikatitus/Final-Patchwork-Playlist-or-well-4-patches-8cb7eec46e5b4059ba19f0863ab97d9c), [Sketch](https://editor.p5js.org/dipikatitus/sketches/_puYB5IvZ)
   * Becky Hsu - [Blog](https://astonishing-galette-e5f.notion.site/Week-13-Finals-d527f7649aa445f6bd10e09f8156f219), [Sketch](https://editor.p5js.org/dipikatitus/sketches/_puYB5IvZ)
* Bingrui Fan - [blog](https://www.notion.so/ICM-final-project-ffd4b75553ff4a8aab2821fce030c77c),[sketch](https://editor.p5js.org/ruiruifane/full/E1t6ncnIf)

   *Dongxu Xie -[Blog](https://wp.nyu.edu/tischschoolofthearts-dx444_icm_documentation/2022/12/09/dongxus-icm-fina…ect_jade-culture/),[Sketch](https://editor.p5js.org/dx444/sketches/okxeesjq9)



***

## Week 12

* RESOURCES FROM CLASS:
   - [Text](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/05_text.md)
   - [String documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
   - [Regular Expression Builder](https://regexr.com/)
   - [Display Strings](https://editor.p5js.org/icm4.0/sketches/Bx95ZWp2z)
   - [Re-order Words](https://editor.p5js.org/icm4.0/sketches/cgHx2OeKd)
   - [Count Words](https://editor.p5js.org/icm4.0/sketches/-mE9aOLiU)

* READ AND WATCH:
   - Read [Machines Beat Humans on a Reading Test. But Do They Understand?](https://www.quantamagazine.org/machines-beat-humans-on-a-reading-test-but-do-they-understand-20191017)
      * What does it mean to understanding something?
   - Watch [Teachable Machine: Image Classification](https://www.youtube.com/watch?v=kwcillcWOg0)

* ADDITIONAL RESOURCES
   * [Comparative word frequency analysis to find unique keywords.](https://github.com/ITPNYU/ICM-2020-Media/blob/master/weeks/05_text.md#going-further)
   * [Tutorials on how to get data from web services.](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/06_data.md#data-apis-and-json)

* DO:
   - [Complete this Worksheet](https://docs.google.com/document/d/1bQV0IA82K8ni7Zz4wq85c6tzbgf7hq3GPHNxE_SHOsg/edit?usp=sharing)
   - Start gathering questions, code samples and source material (images, sounds, colors, text) for your final project. 

***

## Week 11
* RESOURCES FROM CLASS:
   - [Sound Part 2](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/04_sound.md)
   - Code Examples:
      - [Melody Maker](https://editor.p5js.org/icm4.0/sketches/n8dJlFNOB)| [noise()](https://p5js.org/reference/#/p5/noise) | [noise() tutorial](https://www.youtube.com/watch?v=Qf4dIN99e2w)
      - [Harmony Maker](https://editor.p5js.org/icm4.0/sketches/NArBLGfRM)
      - [Modulo Drum](https://editor.p5js.org/icm4.0/sketches/FzyRXOvyy)
      - [Loopy Drum](https://editor.p5js.org/icm4.0/sketches/_ZHgs0L2V)
      - [Shifting pitch using playback rate](https://editor.p5js.org/icm4.0/sketches/mwnxfxQe5w)
      - [Record and Loop Mic Samples](https://editor.p5js.org/icm4.0/sketches/8-VXVgaJO)
   - Listening Examples
      - [Ben Folds Composes Song for Orchestra in 10 minutes](https://www.youtube.com/watch?v=BytUY_AwTUs)
      - [Do-A-Deer](https://www.youtube.com/watch?v=drnBMAEA3AM)
      - [Thai Weightlifter X Space Odyssey](https://drive.google.com/file/d/1NIHbO7qBAcAfeoInTJ8YYEhoIG54858d/view)
      - [It's a hard rain a gonna fallin'](https://www.youtube.com/watch?v=T5al0HmR4to)
      - [O mio caro babbino](https://www.youtube.com/watch?v=RxZSP1Dc78Q&feature=youtu.be&t=50) | [What she's saying?](https://docs.google.com/document/d/1iaB5rMJnrqayn-6vuuCc1cOE-6gJzSIybrGEbc0lyvU/edit?usp=sharing)
      - [Drumming by Steve Reich](https://www.youtube.com/watch?v=doJk4yPwJDk&ab_channel=PDXPercussionGroup)
      - [Les Percussions de Kouroussa](https://www.youtube.com/watch?v=BdBRuHuUhJo&ab_channel=LesPercussionsdeKouroussa)

* DO:
   - Work in pairs. Due next week. Create a 30-60s sound composition. No visuals. Just sound. 
      - Prepare 1-3 words to describe the piece. Listen to what you've made. Adjust your words. 
      - Create a blog post documenting your work. Also include links to other projects that serve as references, inspiration, or deal with similar ideas as your piece.
   - Ideas for what you could do:
      - Design a melody using [this process](https://www.edmprod.com/ultimate-melody-guide/) and figure out an algorithmic way to generate it.
      - Record bits of spoken word and loop them to create music. See [SoundRecorder() Looper](https://editor.p5js.org/icm4.0/sketches/FSIOKFpR4)
      - Use sound samples and manipulate their playback rate() to control pitch instead of the oscillator.
      - Try implementing a different scale with different pitch ratios: [More about scales.](https://en.wikipedia.org/wiki/Scale_(music))
      - Play with Timbre and make use of [p5 Sound's post-processing features](https://p5js.org/reference/#/libraries/p5.sound): Delay, Filter, Reverb, Convolver etc.    

* READ AND WATCH:
   - [3 Tutorial Videos for Text Manipulation](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/05_text.md#tutorials)

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code)
   * Anvay, Briana, and Lan -- [Cute Aggression](https://editor.p5js.org/bwj224/sketches/6qyieKRD-), [Blog Post](https://bingnaa.notion.site/p5-sound-5d00a4039bd14c6d8c3718ac12e48a56)
   * Dipika & Elodie -- [Sketch](https://editor.p5js.org/elodie33/sketches/3pW45Tmqz), [Elodie Blog](https://quilt-peripheral-c4d.notion.site/week-11-sound-ebd4d991d97d479fa1dc4c224dd3a862), [Dipika's Blog](https://www.notion.so/dipikatitus/Week-11-Sound-Assignment-8513de9b357f464487c268150c9ea131)
   * Peter & Alina -- [moo](https://editor.p5js.org/peterzhn/full/eGvcyeffZ), [Blog](https://wp.nyu.edu/peterzhang_itpblog/interactive-audio/)
   * Simran & Dongxu [Project](https://editor.p5js.org/dx444/sketches/h5ZRAywfQ) [Blog](https://wp.nyu.edu/tischschoolofthearts-dx444_icm_documentation/2022/11/18/dongxus-icm-documentation_007/) [Blog2](https://iris-club-2ec.notion.site/W12-SoundCompProject-c6de3025721b4d9faffd4e0a6c39772c)
   * Levitia & Orpheas -- [Radiohead play](https://editor.p5js.org/ok2114/sketches/cOUnwCpuv) , [Blog](https://lvtss.notion.site/Week-11-d930cc8862fd4ead9b0f5458e180b3a4)
   * Becky & Ding --[Blog](https://noble-crate-609.notion.site/week-11-20341c19ec65431c9738c0ef13c6b9ed)
   * Bingrui & Xiaoran --[sketch](https://editor.p5js.org/cxran999/sketches/Azwgtz6we), [blog](https://www.notion.so/ICM-Sound-fc7cc74e9075434abd8bfd5d5bf6b98f)

***

## Week 10
* RESOURCES FROM CLASS:
   - [Sound Part 1](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/03_sound.md)
   - [DO RE MI FA SOL LA TI DO: Scale Ratios](https://docs.google.com/spreadsheets/d/1vvCbnM04wK5RnJKnqWeEB-JNA9OJJilBbvRWvrpW_pg/edit?usp=sharing)
   - [p5.SoundFile](https://editor.p5js.org/icm4.0/sketches/8WJe40eTh)
   - [Mic p5.FFT()](https://editor.p5js.org/icm4.0/sketches/Xs5E9gPoG)
   - [Interactive p5.Oscillator() - Hearing Test](https://editor.p5js.org/icm4.0/sketches/cc1d9pqXA)
   - [Oscillator: Outerspace v. Earth](https://editor.p5js.org/icm4.0/sketches/2RUsbuNNo)
   - Video / Listening Examples
      - [Do-A-Deer](https://www.youtube.com/watch?v=drnBMAEA3AM)


* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/15S0YRwqqGYYU4xFmMPsw-pCxtnjuPLjpv0rr6r-5-Cc/edit?usp=sharing).
   - Work in pairs. Due in 2 weeks. Create a 60s sound composition. No visuals. Just sound.
      - What parameters of sound are you working with? Texture, rhythm, melody, something else?
      - Prepare 1-3 words to describe the sound. 
      - Create a blog post documenting your work. Also include links to other projects that serve as references, inspiration, or deal with similar ideas as your piece.

* READ AND WATCH:
   * [The Science of Pop Music](https://www.dailymotion.com/video/x6fsdpg) | [Transcript](https://subsaga.com/bbc/documentaries/music/2017/the-secret-science-of-pop.html)
      * While you watch, extract the parameters of a pop hit. What are the key ingredients?
   * [Signing, Singing, Speaking: How Language Evolved](https://www.npr.org/templates/story/story.php?storyId=129155123)
   * [Why repeating words sound like music to your brain](https://www.theverge.com/2018/6/8/17443170/repeating-words-sound-to-song-auditory-illusion) - Focus on the last example: "But they sometimes behave so strangely."
   * Introduction to the noise() function: [Tutorial](https://www.youtube.com/watch?v=Qf4dIN99e2w) | [Reference](https://p5js.org/reference/#/p5/noise)

***

# Week 9

* RESOURCES FROM CLASS:
   - [Pixels Part 2: Color](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/02_pixels.md)
   - [push() pop()](https://editor.p5js.org/icm4.0/sketches/Ry2caYVmD)
   - [Mirror](https://editor.p5js.org/icm4.0/sketches/wP4mP8Ij4)
   - [Slit-scan](https://editor.p5js.org/icm4.0/sketches/zCLTiQ4su)
   - [Slit-scan video](https://editor.p5js.org/icm4.0/sketches/Cx6rvfvQD)
   - [Time Delay](https://editor.p5js.org/icm4.0/sketches/C7ojb8xqQ)
   - [Color Theory Examples](https://github.com/ITPNYU/ICM-2020-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)

* DO:
   - Work in pairs. Due next week. Create and/or manipulate an image or video at the pixel level. The image should change over the course of the minute.
   - Demo your experience in class:
      - Use the p5 editor's _**fullscreen**_ link to show your project fullscreen
      - Use createCanvas(windowWidth, windowHeight);
      - Position and size screen elements in relation to the canvas width and height.
      - If your image is not big enough to fill the entire screen, be mindful about the color you select for the canvas.
   - Create a blog post documenting your work. Address / include the following:
      - 1-3 words to describe the image.
      - Links to other projects that serve as references, inspiration, or deal with similar ideas as your piece.
   - Consult resources from syllabus for inspiration. [Pixels Week 1](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/01_pixels.md) | [Pixels Week 2](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/02_pixels.md)

* READ AND WATCH:
   * [Videos 17.1-17.11, Focus on 17.1, 17.3, 17.4, 17.8, 17.11](https://youtu.be/Pn1g1wjxl_0?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW) | [Code](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js_sound)
   *  Chapter 13 through Ex. 13.3 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) - [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728)
   * [More sound stuff](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/03_sound.md)

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code)
* Alina + Becky + Simran [Kandinsky+Munk](https://www.notion.so/ICM-Kandinsky-Munk-5e13c1ada07f40e995bfd08d3179aeb4), [Sketch](https://editor.p5js.org/AliG3386/full/rHL_qaQgV),[Blog](https://iris-club-2ec.notion.site/W9-Pixel-Project-1e62680356fd44a7b1cd5cf3ae81f4f2)
* Peter + Briana [waves](https://bingnaa.notion.site/p5-pixels-9be52f08d6f748058874d93dd385692d), [Sketch](https://editor.p5js.org/peterzhn/full/TtmDi81G1)
* Anvay + Levitia -- [Blog](https://lvtss.notion.site/Week-9-Pixels-Group-Assignment-097fbad0b9f24ecb8b564f5e49f35611), [Sketch](https://editor.p5js.org/lvtss/full/nBgE9obqv)
* Dongxu + Lan -- [Blog](https://wp.nyu.edu/tischschoolofthearts-dx444_icm_documentation/2022/11/04/dongxus-icm-documentation_006/)
[Sketch](https://editor.p5js.org/yichun/sketches/yBM_wAtiD),[FullScreen](https://editor.p5js.org/yichun/full/yBM_wAtiD)
* Dipika + Bingrui -- [blog](https://www.notion.so/dipikatitus/Blog-Manipulating-Pixels-dc0c2be356a24155855abb18fd0ede88) [sketch1](https://editor.p5js.org/dipikatitus/full/BasEbVgo_)[sketch2](https://editor.p5js.org/ruiruifane/sketches/H4oGfgesk)
* Yuke + Elodie -- [Blog](https://www.notion.so/week-9-color-38ba3e4708d64db19b58211f1c6f5bab), [Fullscreen](https://editor.p5js.org/elodie33/full/g6vjH9YZ_), [Video](https://www.youtube.com/watch?v=rB7sroVs-wM)
* Xiaoran + Orpheas -- [Poster points](https://editor.p5js.org/ok2114/full/HojCb6I41), [Blog](https://www.notion.so/Week-9-19312e4101df4bd18f733be911ea321b)


# Week 8
* RESOURCES FROM CLASS:
   - [Pixels Part 1](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/01_pixels.md)
   - [All the ways to create images](https://docs.google.com/document/d/13pGhsnoejJ0ul5add8TpQqGbdZdnILw3xBOM_I53yxA/edit?usp=sharing)
   - [loadImage() versus createImage()](https://editor.p5js.org/icm4.0/sketches/RLUksvNDc)
   - [Converting x,y to i](https://editor.p5js.org/icm4.0/sketches/UkFZnKDee3)
   - [Pixelated cat with get(x,y)](https://editor.p5js.org/icm4.0/sketches/OgOgo9oXQ)
   - [Slow pixelated video mirror with get()](https://editor.p5js.org/icm4.0/sketches/OGSIfgFgy) | [Faster version with pixels[] array](https://editor.p5js.org/icm4.0/sketches/eW8CgcFKWs)
   - [color functions](https://editor.p5js.org/icm4.0/sketches/gIO1MKZW6)
   - [Walking color space with HSB and mouseX](https://editor.p5js.org/icm4.0/sketches/B8y-PccHw)

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1tWfRWUKDXBOJMdgiu6sx7loVwmxKFsxiMV3-hvsi9DE/edit?usp=sharing).
   - Work in pairs. Due in 2 weeks. Create and/or manipulate an image or video at the pixel level to create an alternative of the reality depicted in the source image. Describe in 1-3 keywords how your image feels different from the source image. Create a blog post documenting your work.
   - Consult resources from syllabus for inspiration. [Pixels Week 1](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/01_pixels.md) | [Pixels Week 2](https://github.com/ITPNYU/ICM-2022-Media/blob/master/weeks/02_pixels.md)

* READ AND WATCH:
   * [Why isn't the sky blue? and other questions about how we see(?) or construct color.](https://radiolab.org/episodes/211119-colors)
        * Start at 48:00 for "Why isn't the sky blue?" However the entire show is pretty interesting.
   * [Computational Color](http://printingcode.runemadsen.com/lecture-color/) (Don't worry about Rune.js example code.) | [Accompanying code examples written in p5.js](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
        * [Make your pictures beautiful with a touch of deep learning magic](https://towardsdatascience.com/make-your-pictures-beautiful-with-a-touch-of-machine-learning-magic-31672daa3032) - Mostly look at the pictures in relation to the color pairings in the Computational Color reading.
   * [Introduction to Neural Networks and Pixel Analysis](https://www.youtube.com/watch?v=aircAruvnKk) (20 minutes, but be prepared to spend an hour. Don't try to watch on 2x speed.)