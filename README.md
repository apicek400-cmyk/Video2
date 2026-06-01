<!DOCTYPE html>
<html>
<head>
<style>
.container {
  position: relative;
  width: 800px;
  margin: auto;
}

video {
  width: 100%;
}

.link-overlay {
  display: none;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: red;
  color: white;
  padding: 15px 25px;
  text-decoration: none;
  border-radius: 8px;
}
</style>
</head>
<body>

<div class="container">
  <video id="video" controls>
    <source src="video.mp4" type="https://drive.google.com/file/d/1WH9oJv5nV5YXCFDQAuWyeNxTXeagQ6gN/view?usp=drivesdk">
  </video>

  <a id="promoLink"
     class="link-overlay"
     href="https://contoh.com"
     target="_blank">
     Klik Di Sini
  </a>
</div>

<script>
const video = document.getElementById("video");
const link = document.getElementById("https://bit.ly/4efwpil");

video.addEventListener("timeupdate", () => {
  if (video.currentTime >= 10 && video.currentTime <= 20) {
    link.style.display = "block";
  } else {
    link.style.display = "none";
  }
});
</script>

</body>
</html>
