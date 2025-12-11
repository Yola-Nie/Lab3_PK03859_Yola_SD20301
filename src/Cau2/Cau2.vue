<script setup>
import { ref } from 'vue';
const role=ref('Đọc nhiều')
const docNhieu=()=>{
  role.value="Đọc nhiều"
}
const xemNhieu=()=>{
  role.value="Xem nhiều"
}
</script>
<style scoped>
.hover:hover{
    background-color: royalblue;
}
.muc{
    background-color: blue;
    color: white;
    padding: 2px 6px;
    border-radius: 25%;
    display: inline-block;
}
</style>
<template>
    <div>
    <div class="d-flex align-items-center" style="height: 4rem; background-color:#98AFC7;">
      <div class="mx-5">
        <h5>Energi Pilates</h5>
      </div>

      <div class="d-flex align-items-center">
        <p class="mx-3"><i class="bi bi-list me-2"></i>Bài viết</p>
        <p class="mx-3"><i class="bi bi-film me-2"></i>Video</p>
        <p class="mx-3"><i class="bi bi-info-circle me-2"></i>Giới thiệu</p>
        <p class="mx-3"><i class="bi bi-calendar-event me-2"></i>Sự kiện</p>
        <p class="mx-3"><i class="bi bi-person me-2"></i>Tài khoản</p>
      </div>

      <div class="d-flex align-items-center ms-auto">
        <p class="mx-3">Tiếng Việt</p>
        <p class="mx-3">Tiếng Anh</p>
      </div>
    </div>

    <div id="myCarousel" class="carousel slide" data-bs-ride="carousel" data-bs-interval="2000">
      <div class="carousel-inner">
        <div class="carousel-item active">
          <img class="img" src="https://gameart2d.digiart.academy/wp-content/uploads/2024/06/Nhan-Vat_11zon-scaled.webp" />
        </div>
        <div class="carousel-item">
          <img class="img" src="https://tse4.mm.bing.net/th/id/OIP.l7qh7eRNYSBloCPct_1wPwHaEJ?cb=ucfimg2ucfimg=1&w=2000&h=1121&rs=1&pid=ImgDetMain&o=7&rm=3" />
        </div>
        <div class="carousel-item">
          <img class="img" src="https://tse3.mm.bing.net/th/id/OIP.4B3JLj2l5ak1DGoxW6YG9gHaEJ?cb=ucfimg2ucfimg=1&w=1380&h=773&rs=1&pid=ImgDetMain&o=7&rm=3" />
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#myCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon"></span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#myCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon"></span>
      </button>
    </div>
  </div>
  <div class="container my-4 d-flex gap-4">
    <div style="width: 25rem;">
      <div class="p-3" style="width: 300px;">
        <h2 style="color:royalblue;">Về tôi</h2>
        <div class="card align-items-center p-3 bg-light shadow" style="width: 25rem;">
            <img :src="avatar" alt="Avatar" class="rounded-circle mt-5" style="width: 16em; height: 16em;" />
            <div class="me-auto mt-5" style="width: 18em;">
                <h5 class="mb-3">Giới thiệu bản thân</h5>
                <p>{{ name }}, {{ info }}</p>
                <p>{{ chamngon }}</p>
            </div>
        </div>
        <div style="width: 25rem;" class="mt-5">
            <div class="d-flex">
              <h3 style="color:royalblue;"><button class="nav-link" @click="docNhieu">Đọc nhiều</button></h3>
              <h3 class="ms-5" style="color:royalblue;"><button class="nav-link" @click="xemNhieu">Xem nhiều</button></h3>
            </div>
            <div v-if="role=='Đọc nhiều'">
              <div class="d-flex align-items-center mb-2 flex-fill">
                  <img :src="firstImg" class="img-fluid me-2" style="max-width: 9rem;" />
                  <p class="flex-grow-1 mb-0">{{ firstContent }}</p>
              </div>
              <div class="d-flex align-items-center mb-2 flex-fill">
                  <img :src="thirdImg" class="img-fluid me-2" style="max-width: 9rem;" />
                  <p class="flex-grow-1 mb-0">{{ thirdContent }}</p>
              </div>
              <div class="d-flex align-items-center mb-2 flex-fill">
                  <img :src="fourthImg" class="img-fluid me-2" style="max-width: 9rem;" />
                  <p class="flex-grow-1 mb-0">{{ fourthContent }}</p>
              </div>
            </div>
            <div v-else="role=='Xem nhiều'">
              <div class="d-flex align-items-center mb-2 flex-fill">
                  <img :src="secondImg" class="img-fluid me-2" style="max-width: 9rem;" />
                  <p class="flex-grow-1 mb-0">{{ secondContent }}</p>
              </div>
            </div>
        </div>
      </div>
    </div>
    <div style="width: 50rem; height: 25rem">
        <div class="p-3">
            <h2 style="color:royalblue;">Blog của tôi</h2>
            <div class="bg-light" style="height: 35rem;">
                <div class="bg-light d-flex p-3 gap-4" style="height: 32rem">
                    <div class="bg-white card p-2" style="width: 25rem; height:30rem">
                        <p>{{ title }}<span class="bi bi-chat-square-fill">16</span></p>
                        <hr class="my-3" style="border-top: 2px solid black;">
                        <img :src="picture"></img>
                        <p>{{ mota }}</p>
                    </div>
                    <div class="bg-white card p-2 d-flex flex-column" style="height: 30rem;">
                        <div class="d-flex align-items-center mb-2 flex-fill">
                            <img :src="firstImg" class="img-fluid me-2" style="max-width: 9rem;" />
                            <p class="flex-grow-1 mb-0">{{ firstContent }}</p>
                        </div>
                        <div class="d-flex align-items-center mb-2 flex-fill">
                            <img :src="secondImg" class="img-fluid me-2" style="max-width: 9rem;" />
                            <p class="flex-grow-1 mb-0">{{ secondContent }}</p>
                        </div>
                        <div class="d-flex align-items-center mb-2 flex-fill">
                            <img :src="thirdImg" class="img-fluid me-2" style="max-width: 9rem;" />
                            <p class="flex-grow-1 mb-0">{{ thirdContent }}</p>
                        </div>
                        <div class="d-flex align-items-center mb-2 flex-fill">
                            <img :src="fourthImg" class="img-fluid me-2" style="max-width: 9rem;" />
                            <p class="flex-grow-1 mb-0">{{ fourthContent }}</p>
                        </div>
                    </div>
                </div>
                <div class="d-flex justify-content-center">
                    <button class="btn btn-primary">Xem thêm</button>
                </div>
            </div>
        </div>
        <div class="p-3">
            <div class="text-center" style="color:royalblue;"><h2>Video đừng bỏ lỡ</h2></div>
            <div style="height: 35rem;">
                <div class="d-flex ">
                    <div class="m-2 p-2 card flex-fill" style="width: 23rem;">
                        <img class="anh" src="https://blogradio.vn/uploads/image/2023/08/29/8d53f0c8f90dd0166ea449ab4c8e4dd5_dixahondetruongthanh.png"></img>
                        <h5>Đi xa hơn để trưởng thành hơn</h5>
                        <p>Đi xa không chỉ là rời khỏi nơi quen thuộc, mà còn là thử thách bản thân, học hỏi trải nghiệm mới, trưởng thành trong tư duy và cảm xúc.</p>
                    </div>
                    <div class="m-2 p-2 card flex-fill" style="width: 23rem;">
                        <img class="anh" src="https://th.bing.com/th/id/R.8c2893332b81521014682b2fd56c6075?rik=%2feZn0Lod8IeogA&pid=ImgRaw&r=0"></img>
                        <h5>Chút tâm tư những ngày cuối năm</h5>
                        <p>Những ngày cuối năm luôn mang chút lắng đọng, nhớ lại niềm vui, nỗi buồn, suy ngẫm về bản thân và ấp ủ những hy vọng mới cho năm tới.</p>
                    </div>
                </div>
                <div class="d-flex">
                    <div class="m-2 p-2 card flex-fill" style="width: 23rem;">
                        <img class="anh" src="https://i.ytimg.com/vi/c7asCTKi7RQ/maxresdefault.jpg"></img>
                        <h5>Ước gì được trở về tuổi thơ</h5>
                        <p>Ước gì được trở về tuổi thơ, nơi vô lo vô nghĩ, chạy nhảy bên bạn bè, cười đùa dưới nắng, và mọi buồn phiền dường như chẳng hề tồn tại.</p>
                    </div>
                    <div class="m-2 p-2 card flex-fill" style="width: 23rem;">
                        <img class="anh" src="https://quatangbaoloi.vn/ckfinder/userfiles/images/qua-tang-y-nghia/2023/12-2023/3_nguoi_thay_vi_dai_0df617620b.png"></img>
                        <h5>Ba người thầy vĩ đại</h5>
                        <p>Ba người thầy vĩ đại không chỉ truyền kiến thức, mà còn dạy cách sống, rèn ý chí và mở ra cánh cửa tri thức, để học trò trưởng thành và tự tin hơn.</p>
                    </div>
                </div>
                <div class="d-flex justify-content-center">
                    <button class="btn btn-primary">Xem thêm</button>
                </div>
            </div>
        </div>
    </div>
  </div>
</template>

<script>
export default {
data() {
    return {
      picture: 'https://tse2.mm.bing.net/th/id/OIP.iDHqmavCgTnT8MyvLjHDFQHaE8?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3',
      title: 'Phương pháp tập Pilates giúp phục hồi chấn thương cột sống',
      mota: 'Ngoài việc giúp duy trì vớc dâng cải thiện sự linh hoạt, đèo đại cho người tập, Pilates giúp cơ bắp và các khớp mọc dài hơn, kéo giản',
      avatar: 'https://tse2.mm.bing.net/th/id/OIP.YoTUWMoKovQT0gCYOYMwzwHaHa?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3',
      name: 'TS. Trần Hoàng',
      info: 'Tổ chức Tư vấn sức khỏe quốc tế độc lập',
      chamngon: 'Châm ngôn: Ta không được chọn nơi mình sinh ra, nhưng ta được chọn cách mình sẽ sống',
      firstContent: 'Biết ơn đời, đời sẽ thương ta',
      firstImg: 'https://norskemagasinet.com/wp-content/uploads/sites/5/2021/04/shutterstock_548138944-copy-scaled.jpg',
      thirdImg: 'https://tse4.mm.bing.net/th/id/OIP.I2Mpbm6Ei3g0CbueMKS7IQHaD6?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3',
      fourthImg: 'https://tse1.mm.bing.net/th/id/OIP.ztbfY6RwEqPl7FoRHhbvogHaE8?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3',
      thirdContent: '10 công dụng bất ngờ của dầu dừa',
      fourthContent: 'Lợi ích khi ăn rau mỗi ngày',
      secondImg: 'https://suckhoedoisong.qltns.mediacdn.vn/Images/thanhloan/2016/06/05/tac-dung-cua-qua-cam-1.jpg',
      secondContent: '9 tác dụng tuyệt vời của quả cam',
    }
  }
}
</script>
<style scoped>
.img {
  width: 100%;
  height: 500px;
}
</style>