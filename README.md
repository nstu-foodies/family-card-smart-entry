
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Family Card Smart Entry</title>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f2f6f3;font-family:Arial,sans-serif;color:#20352a}
header{background:#087b48;color:white;padding:22px 16px}
header h2{margin:0;font-size:23px}
header p{margin:7px 0 0;font-size:13px}
main{max-width:650px;margin:18px auto;padding:0 13px}
.card{background:white;padding:17px;border-radius:14px;margin-bottom:15px;box-shadow:0 2px 9px #0000000c}
h3{margin:0 0 14px;color:#087b48}
label{display:block;font-size:14px;font-weight:bold;margin:12px 0 6px}
input,textarea,select{width:100%;padding:12px;border:1px solid #ccd8d0;border-radius:8px;font-size:15px;background:white}
textarea{min-height:105px;resize:vertical}
button{border:0;border-radius:9px;padding:13px 15px;font-size:15px;font-weight:bold;cursor:pointer}
.primary{background:#087b48;color:white;width:100%;margin-top:12px}
.secondary{background:#e5f3e9;color:#087b48}
.warning{background:#fff4dc;padding:11px;border-radius:8px;font-size:13px;line-height:1.6}
#preview{width:100%;max-height:280px;object-fit:contain;display:none;margin-top:12px;border-radius:8px}
#status{font-size:13px;color:#087b48;margin-top:10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:420px){.grid{grid-template-columns:1fr}}
small{color:#69766e}
</style>
</head>
<body>
<header>
<h2>Family Card Smart Entry</h2>
<p>Document Scanner & Smart Data Entry</p>
</header>

<main>
<div class="card">
<h3>১. ডকুমেন্ট নির্বাচন</h3>
<label>ডকুমেন্টের ধরন</label>
<select id="kind">
<option value="NID">জাতীয় পরিচয়পত্র (NID)</option>
<option value="birth">জন্মনিবন্ধন</option>
</select>

<label>ছবি তুলুন অথবা গ্যালারি থেকে নিন</label>
<input type="file" id="photo" accept="image/*" capture="environment">
<img id="preview" alt="Document preview">
<button class="primary" id="scan">ছবি স্ক্যান করে তথ্য পড়ুন</button>
<div id="status"></div>
</div>

<div class="card">
<h3>২. শনাক্ত করা তথ্য যাচাই ও সংশোধন</h3>
<label>নাম (বাংলা)</label>
<input id="bn" placeholder="বাংলা নাম">

<label>নাম (ইংরেজি)</label>
<input id="en" placeholder="English Name">

<label>পিতার নাম (বাংলা)</label>
<input id="father" placeholder="পিতার নাম">

<label>মাতার নাম (বাংলা)</label>
<input id="mother" placeholder="মাতার নাম">

<label>জন্ম তারিখ</label>
<input id="dob" placeholder="দিন/মাস/বছর">

<label>NID / জন্মনিবন্ধন নম্বর</label>
<input id="number" inputmode="numeric" placeholder="১০ অথবা ১৭ ডিজিট">

<div class="warning" style="margin-top:13px">
১৩ ডিজিটের NID পাওয়া গেলে জন্মসাল যুক্ত করার প্রস্তাব দেখানো হবে। যাচাই না করে নম্বর ব্যবহার করবেন না।
</div>
<button class="secondary" id="format">১৩ ডিজিটের NID যাচাই ও জন্মসাল যোগ</button>
<button class="primary" id="copy">সব তথ্য একসঙ্গে কপি করুন</button>
</div>

<div class="card">
<h3>৩. OCR থেকে পাওয়া সম্পূর্ণ লেখা</h3>
<small>এখানে স্ক্যান করা ডকুমেন্টের লেখা দেখা যাবে। প্রয়োজন হলে মিলিয়ে নিন।</small>
<textarea id="raw" placeholder="স্ক্যানের পর লেখা এখানে আসবে..."></textarea>
<button class="secondary" id="copyRaw">OCR-এর সম্পূর্ণ লেখা কপি</button>
</div>

<div class="card">
<div class="warning">
<strong>গোপনীয়তা:</strong> এই অ্যাপের কোডে কোনো ডেটাবেজ বা তথ্য সংরক্ষণের ব্যবস্থা নেই। OCR ব্রাউজারেই চলার জন্য তৈরি। OCR লাইব্রেরি ও ভাষার ডেটা ইন্টারনেট থেকে লোড হবে। ব্যক্তিগত ডকুমেন্ট অন্য কোথাও আপলোড করবেন না।
</div>
</div>
</main>

<script>
const $ = id => document.getElementById(id);
let selectedImage = null;

$('photo').addEventListener('change', e => {
 const file = e.target.files[0];
 if(!file) return;
 selectedImage = file;
 $('preview').src = URL.createObjectURL(file);
 $('preview').style.display = 'block';
 $('status').textContent = 'ছবি নেওয়া হয়েছে। স্ক্যান করতে চাপ দিন।';
});

function clean(s){
 return (s || '').replace(/\s+/g,' ').trim();
}

function findLine(text, labels){
 const lines = text.split(/\n/).map(clean).filter(Boolean);
 for(let line of lines){
  for(let label of labels){
   const pos = line.toLowerCase().indexOf(label.toLowerCase());
   if(pos >= 0){
    let value = clean(line.slice(pos + label.length).replace(/^[:：\- ]+/,''));
    if(value.length > 1) return value;
   }
  }
 }
 return '';
}

function extract(text){
 const normalized = text.replace(/\r/g,'\n');
 const bn = findLine(normalized,['নাম (বাংলা)','নাম বাংলা','নাম:','নামঃ']);
 const en = findLine(normalized,['Name','নাম (ইংরেজি)']);
 const father = findLine(normalized,['পিতার নাম','পিতা:','পিতাঃ']);
 const mother = findLine(normalized,['মাতার নাম','মাতা:','মাতাঃ']);
 const dateMatch = normalized.match(/(?:\d{1,2}[\/\-\.]\d{1,2}[\/\-\.]\d{4}|\d{4}[\/\-\.]\d{1,2}[\/\-\.]\d{1,2})/);
 const digits = normalized.match(/(?:\d[\d\s-]{8,20}\d)/g) || [];
 const number = digits.map(x=>x.replace(/\D/g,''))
   .find(x=>[10,13,17].includes(x.length)) || '';

 if(bn) $('bn').value = bn;
 if(en) $('en').value = en;
 if(father) $('father').value = father;
 if(mother) $('mother').value = mother;
 if(dateMatch) $('dob').value = dateMatch[0];
 if(number) $('number').value = number;
}

$('scan').addEventListener('click', async ()=>{
 if(!selectedImage){
  $('status').textContent = 'আগে একটি ছবি নির্বাচন করুন।';
  return;
 }
 if(!window.Tesseract){
  $('status').textContent = 'OCR চালু হয়নি। ইন্টারনেট সংযোগ পরীক্ষা করুন।';
  return;
 }
 $('scan').disabled = true;
 $('status').textContent = 'ছবি পড়া হচ্ছে। অপেক্ষা করুন...';
 try{
  const result = await Tesseract.recognize(selectedImage,'ben+eng',{
   logger:m=>{
    if(m.status) $('status').textContent =
      m.status + (m.progress ? ' — '+Math.round(m.progress*100)+'%' : '');
   }
  });
  const text = result.data.text || '';
  $('raw').value = text;
  extract(text);
  $('status').textContent =
    'স্ক্যান সম্পন্ন। সব তথ্য মিলিয়ে সংশোধন করুন।';
 }catch(err){
  $('status').textContent = 'স্ক্যান হয়নি। আবার চেষ্টা করুন অথবা OCR লেখা যাচাই করুন।';
 }finally{
  $('scan').disabled = false;
 }
});

$('format').addEventListener('click',()=>{
 const n = $('number').value.replace(/\D/g,'');
 const dob = $('dob').value;
 const yearMatch = dob.match(/(?:19|20)\d{2}/);
 if(n.length !== 13){
  alert('এখানে ঠিক ১৩ ডিজিটের নম্বর থাকতে হবে।');
  return;
 }
 if(!yearMatch){
  alert('জন্মতারিখ থেকে জন্মসাল পাওয়া যায়নি। আগে জন্মতারিখ যাচাই করুন।');
  return;
 }
 $('number').value = yearMatch[0]+n;
 alert('জন্মসাল যুক্ত করা হয়েছে। মূল সনদের সঙ্গে মিলিয়ে যাচাই করুন।');
});

$('copy').addEventListener('click',async()=>{
 const values = ['bn','en','father','mother','dob','number'].map(id=>$(id).value.trim());
 const text = values.join('\t');
 try{
  await navigator.clipboard.writeText(text);
  alert('সব তথ্য কপি হয়েছে।');
 }catch(e){
  $('raw').value = text;
  $('raw').select();
  alert('নিচের লেখা সিলেক্ট করে Copy করুন।');
 }
});

$('copyRaw').addEventListener('click',async()=>{
 try{
  await navigator.clipboard.writeText($('raw').value);
  alert('OCR লেখা কপি হয়েছে।');
 }catch(e){
  $('raw').select();
  alert('লেখা সিলেক্ট করে Copy করুন।');
 }
});
</script>
</body>
</html>
