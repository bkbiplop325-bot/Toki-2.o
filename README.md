<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bar Platform 2026</title>

<!-- Firebase SDKs -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-storage-compat.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',Arial,sans-serif;}
body{background:#f5f6fa;color:#1c1c1e;}
.topbar{background:#fff;padding:12px 16px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;box-shadow:0 2px 4px rgba(0,0,0,0.08);z-index:10;border-radius:0 0 15px 15px;}
.topbar .logo{font-weight:bold;font-size:22px;color:#6c63ff;}
.top-icons span{margin-right:15px;font-size:22px;cursor:pointer;}
.top-icons .avatar{width:40px;height:40px;border-radius:50%;cursor:pointer;}

/* Stories */
.stories{display:flex;gap:12px;padding:12px;overflow-x:auto;background:#fff;margin-top:5px;border-radius:12px;}
.story{min-width:70px;height:70px;background:#dcdde1;border-radius:15px;display:flex;align-items:center;justify-content:center;font-size:12px;flex-shrink:0;cursor:pointer;transition:transform .2s;}
.story:hover{transform:scale(1.05);}
.story.create{background:#6c63ff;color:#fff;font-size:24px;}

/* Feed */
.feed{padding:10px 5px;}
.post{background:#fff;padding:12px;border-radius:15px;margin-bottom:12px;box-shadow:0 2px 6px rgba(0,0,0,0.08);}
.post-header{display:flex;gap:10px;align-items:center;margin-bottom:5px;}
.post-header img{width:40px;height:40px;border-radius:50%;}
.post p{margin:5px 0;font-size:14px;}
.post-img{width:100%;height:auto;border-radius:15px;margin:10px 0;object-fit:cover;}
.post-actions{display:flex;justify-content:space-around;margin-top:8px;}
.post-actions button{padding:6px 12px;border:none;border-radius:8px;background:#e4e6eb;cursor:pointer;font-size:14px;transition:all .2s;}
.post-actions button:hover{background:#d8dadf;}

/* Bottom Nav */
.bottom-nav{position:fixed;bottom:0;width:100%;background:#fff;display:flex;justify-content:space-around;padding:12px 0;box-shadow:0 -2px 4px rgba(0,0,0,0.1);border-radius:15px 15px 0 0;}
.bottom-nav span{font-size:26px;cursor:pointer;}
.bottom-nav .add{background:#6c63ff;color:#fff;padding:10px;border-radius:50%;transition:transform .2s;}
.bottom-nav .add:hover{transform:scale(1.1);}

/* Modal */
.modal{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);justify-content:center;align-items:center;z-index:100;}
.modal-content{background:#fff;padding:20px;border-radius:15px;width:90%;max-width:400px;display:flex;flex-direction:column;gap:10px;}
.modal-content input, .modal-content button, .modal-content select{width:100%;padding:10px;border-radius:8px;border:1px solid #ccc;font-size:14px;}
.modal-content button{background:#6c63ff;color:#fff;border:none;cursor:pointer;transition:all .2s;}
.modal-content button:hover{background:#574fd6;}

/* Admin Panel */
#adminPanel{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#fff;z-index:200;overflow:auto;padding:20px;}
.adminPost{background:#f0f0f0;padding:10px;margin-bottom:10px;border-radius:10px;}
#creatorPanel{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#fff;z-index:210;overflow:auto;padding:20px;}
.creatorPost{background:#f9f9f9;padding:10px;margin-bottom:10px;border-radius:10px;}
</style>
</head>
<body>

<!-- Top Bar -->
<header class="topbar">
  <div class="logo">Bar</div>
  <div class="top-icons">
    <span id="searchBtn">🔍</span>
    <span id="notifyBtn">🔔</span>
    <span id="chatBtn">💬</span>
    <img class="avatar" src="https://i.pravatar.cc/40" id="userAvatar"/>
  </div>
</header>

<!-- Stories -->
<section class="stories">
  <div class="story create" id="createStory">＋</div>
  <div class="story">Sarah Tech</div>
  <div class="story">Gaming Pro</div>
  <div class="story">Travel Life</div>
  <div class="story">Music Beats</div>
</section>

<!-- Feed -->
<main class="feed" id="feed"></main>

<!-- Bottom Nav -->
<nav class="bottom-nav">
  <span id="homeBtn">🏠</span>
  <span id="exploreBtn">🧭</span>
  <span class="add" id="uploadBtn">＋</span>
  <span id="videosBtn">▶</span>
  <span id="profileBtn">👤</span>
</nav>

<!-- Upload Modal -->
<div class="modal" id="uploadModal">
  <div class="modal-content">
    <h3>Create Post / Upload Video</h3>
    <input type="text" id="postText" placeholder="Write something...">
    <input type="file" id="postVideo">
    <select id="monetizeOption">
      <option value="none">No Monetization</option>
      <option value="ads">Enable Ads</option>
      <option value="tips">Enable Tips</option>
    </select>
    <button id="submitPost">Upload</button>
    <button id="closeModal">Cancel</button>
  </div>
</div>

<!-- Admin Panel -->
<div id="adminPanel">
  <h2>Admin Dashboard</h2>
  <div id="adminPosts"></div>
  <button onclick="closeAdmin()">Close Admin</button>
</div>

<!-- Creator Panel -->
<div id="creatorPanel">
  <h2>Creator Dashboard</h2>
  <div id="creatorPosts"></div>
  <button onclick="closeCreator()">Close Creator</button>
</div>

<script>
/* ===== Firebase Config ===== */
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();
const storage = firebase.storage();

/* ===== UI Elements ===== */
const feed = document.getElementById('feed');
const uploadBtn = document.getElementById('uploadBtn');
const uploadModal = document.getElementById('uploadModal');
const closeModal = document.getElementById('closeModal');
const submitPost = document.getElementById('submitPost');
const postText = document.getElementById('postText');
const postVideo = document.getElementById('postVideo');
const monetizeOption = document.getElementById('monetizeOption');
const adminPanel = document.getElementById('adminPanel');
const adminPosts = document.getElementById('adminPosts');
const creatorPanel = document.getElementById('creatorPanel');
const creatorPosts = document.getElementById('creatorPosts');

/* ===== Upload / Post Handling ===== */
uploadBtn.addEventListener('click',()=>uploadModal.style.display='flex');
closeModal.addEventListener('click',()=>uploadModal.style.display='none');

submitPost.addEventListener('click',()=>{
  const text = postText.value;
  const file = postVideo.files[0];
  const monetize = monetizeOption.value;
  if(!text && !file){ alert("Write something or select video!"); return; }
  const postData = { text, videoUrl:"", timestamp:Date.now(), monetize, likes:0, comments:0 };

  if(file){
    const storageRef = storage.ref('videos/'+file.name);
    storageRef.put(file).then(()=>storageRef.getDownloadURL().then(url=>{
      postData.videoUrl=url;
      savePost(postData);
    }));
  } else { savePost(postData); }
});

function savePost(postData){
  db.collection('posts').add(postData).then(()=>{
    uploadModal.style.display='none';
    postText.value=''; postVideo.value=''; monetizeOption.value='none';
    loadPosts(); loadAdminPosts(); loadCreatorPosts();
  });
}

/* ===== Load Posts ===== */
function loadPosts(){
  feed.innerHTML='';
  db.collection('posts').orderBy('timestamp','desc').get().then(snapshot=>{
    snapshot.forEach(doc=>{
      const data = doc.data();
      const postDiv = document.createElement('div');
      postDiv.className='post';
      postDiv.innerHTML=`
        <div class="post-header">
          <img src="https://i.pravatar.cc/40"/>
          <div><b>User</b><br><small>${new Date(data.timestamp).toLocaleString()}</small></div>
        </div>
        <p>${data.text}</p>
        ${data.videoUrl?`<video class="post-img" controls src="${data.videoUrl}"></video>`:''}
        <p>Monetization: ${data.monetize}</p>
        <div class="post-actions">
          <button onclick="likePost(this)">👍 Like</button>
          <button onclick="commentPost()">💬 Comment</button>
          <button onclick="sharePost()">↗ Share</button>
        </div>
      `;
      feed.appendChild(postDiv);
    });
  });
}

/* ===== Admin Panel ===== */
function loadAdminPosts(){
  adminPosts.innerHTML='';
  db.collection('posts').orderBy('timestamp','desc').get().then(snapshot=>{
    snapshot.forEach(doc=>{
      const data = doc.data();
      const div = document.createElement('div');
      div.className='adminPost';
      div.innerHTML=`<b>${data.text}</b> | Monetize: ${data.monetize} | <button onclick="deletePost('${doc.id}')">Delete</button>`;
      adminPosts.appendChild(div);
    });
  });
}
function deletePost(id){ db.collection('posts').doc(id).delete().then(()=>loadAdminPosts()); }
function closeAdmin(){ adminPanel.style.display='none'; }

/* ===== Creator Panel ===== */
function loadCreatorPosts(){
  creatorPosts.innerHTML='';
  db.collection('posts').orderBy('timestamp','desc').get().then(snapshot=>{
    snapshot.forEach(doc=>{
      const data = doc.data();
      const div = document.createElement('div');
      div.className='creatorPost';
      div.innerHTML=`<b>${data.text}</b> | Monetize: ${data.monetize} | Likes: ${data.likes}`;
      creatorPosts.appendChild(div);
    });
  });
}
function closeCreator(){ creatorPanel.style.display='none'; }

/* ===== Like / Comment / Share ===== */
function likePost(btn){ btn.innerText = btn.innerText.includes('Liked')?'👍 Like':'👍 Liked'; }
function commentPost(){ alert("Comment system coming soon!"); }
function sharePost(){ alert("Share system coming soon!"); }

/* ===== Initial Load ===== */
loadPosts();
loadAdminPosts();
loadCreatorPosts();
</script>
</body>
</html># Toki-2.o
This is a social media
