<!-- Navbar start -->
<div class="container-fluid nav-bar">
    <div class="container">
        <nav class="navbar navbar-light navbar-expand-lg py-4">
            <a href="index.html" class="navbar-brand">
                <h1 class="text-primary fw-bold mb-0">Cater<span class="text-dark">Serv</span></h1>
            </a>
            <button class="navbar-toggler py-2 px-3" type="button" data-bs-toggle="collapse" data-bs-target="#navbarCollapse">
                <span class="fa fa-bars text-primary"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarCollapse">
                <div class="navbar-nav mx-auto">
                    <a href="index.html" class="nav-item nav-link active">Home</a>
                    <a href="about.html" class="nav-item nav-link">About</a>
                    <a href="service.html" class="nav-item nav-link">Services</a>
                    <a href="event.html" class="nav-item nav-link">Events</a>
                    <a href="menu.html" class="nav-item nav-link">Menu</a>
                    <div class="nav-item dropdown">
                        <a href="#" class="nav-link dropdown-toggle" data-bs-toggle="dropdown">Pages</a>
                        <div class="dropdown-menu bg-light">
                            <a href="book.html" class="dropdown-item">Booking</a>
                            <a href="blog.html" class="dropdown-item">Our Blog</a>
                            <a href="team.html" class="dropdown-item">Our Team</a>
                            <a href="testimonial.html" class="dropdown-item">Testimonial</a>
                            <a href="404.html" class="dropdown-item">404 Page</a>
                        </div>
                    </div>
                    <a href="contact.html" class="nav-item nav-link">Contact</a>
                </div>
                <button class="btn-search btn btn-primary btn-md-square me-4 rounded-circle d-none d-lg-inline-flex" data-bs-toggle="modal" data-bs-target="#searchModal"
                    ><i class="fas fa-search"></i></button>
                <a href="" class="btn btn-primary py-2 px-4 d-none d-xl-inline-block rounded-pill">Book Now</a>
            </div>
        </nav>
    </div>
</div>
<!-- Navbar End -->

<!-- Hero Start -->
<div class="container-fluid bg-light mt-0 mb-5">
    <div class="container">
        <div class="row g-5 align-items-center">
            <div class="col-lg-7 col-md-12">
                <small class="d-inline-block fw-bold text-dark text-uppercase bg-light border border-primary rounded-pill px-4 py-1 mb-4 animated bounceInDown"
                    >Welcome to CaterServ</small>
                <h1 class="display-1 mb-4 animated bounceInDown">Book <span class="text-primary">Cater</span>Serv For Your Dream Event</h1>
                <a href="" class="btn btn-primary border-0 rounded-pill py-3 px-4 px-md-5 me-4 animated bounceInLeft">Book Now</a>
                <a href="" class="btn btn-primary border-0 rounded-pill py-3 px-4 px-md-5 animated bounceInLeft">Know More</a>
            </div>
            <div class="col-lg-5 col-md-12 d-none d-lg-block">
                <div class="wrapper">
                    <div class="row0 row1">
                        <div class="diamond"><img src="/img/table1.jpg" /></div>
                        <div class="diamond"><img src="/img/table2.jpeg" /></div>
                    </div>
                    <div class="row0">
                        <div class="diamond central"><img src="/img/preview_ozpokfcmltnusmpryjthkyqoz.jpg" /></div>
                    </div>
                    <div class="row0 row2">
                        <div class="diamond"><img src="/img/table3.jpeg" /></div>
                        <div class="diamond"><img src="/img/table4.jpeg" /></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Hero End -->

<style>
    .diamond img {
        transition: transform 0.5s ease;
    }
    .wrapper {
        display: flex;
        flex-direction: column;
        align-items: center;
        position: relative;
        top: -50px;
    }
    .row0 {
        display: flex;
        gap: 90px;
        position: absolute;
    }
    .diamond {
        width: 130px;
        height: 130px;
        background: #ddd;
        transform: rotate(45deg);
        overflow: hidden;
        display: flex;
        align-items: center;
        justify-content: center;
        box-shadow: #d4a762 -4px 4px;
        border-radius: 10px;
    }
    .row1 {
        top: -90px;
    }
    .row2 {
        top: 105px;
    }
    .central {
        z-index: 999;
        width: 145px;
        height: 145px;
    }
    .diamond img {
        transform: rotate(-45deg);
        width: 180%;
    }
    .diamond img:hover {
        transform: scale(2) rotate(-45deg);
    }
</style>
