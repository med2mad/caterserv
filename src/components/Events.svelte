<script>
    let current = $state("All");
    let events = $state([
        { type: "Cocktail", image: "event-1.jpg" },
        { type: "Corporate", image: "ee8a1a90a2a1713989e69905ff17a431.jpg" },
        { type: "mariage", image: "56976861_2133004943420605_3508381277399023616_n.jpg" },
        { type: "Cocktail", image: "event-3.jpg" },
        { type: "mariage", image: "I569fiKPLiIgGFuMFbIxf3YQGSO9h1bPsU6b2XTz.webp" },
        { type: "Corporate", image: "event-6.jpg" },
        { type: "Cocktail", image: "buffet.jpg" },
        { type: "Buffet", image: "event-8.jpg" },
        { type: "mariage", image: "table4.jpeg" },
        { type: "Cocktail", image: "preview_ozpokfcmltnusmpryjthkyqoz.jpg" },
        { type: "mariage", image: "unnamed.jpg" },
        { type: "mariage", image: "table2.jpeg" },
        { type: "mariage", image: "c1b5955ebcbf91824a2ba67a55e349ef.jpg" },
        { type: "mariage", image: "gat1.jpeg" },
        { type: "Buffet", image: "buffet-marocain_ci3.jpg" },
    ]);
</script>

<div class="container-fluid event">
    <div class="container">
        <div class="text-center wow bounceInUp" data-wow-delay="0.1s">
            <small class="d-inline-block fw-bold text-dark text-uppercase bg-light border border-primary rounded-pill px-4 py-1 mb-3">Latest Events</small>
            <h1 class="display-5 mb-5">Our Social & Professional Events Gallery</h1>
        </div>
        <div class="tab-class text-center">
            <ul class="nav nav-pills mb-5 wow bounceInUp" data-wow-delay="0.1s">
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "All")}
                        class:activebutton={current == "All"}
                        class="d-flex mx-2 py-2 border border-primary bg-light rounded-pill active"
                        data-bs-toggle="pill">
                        <span class="text-dark">TOUS</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "mariage")}
                        class:activebutton={current == "mariage"}
                        class="d-flex py-2 mx-2 border border-primary bg-light rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark">Mariage</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "Corporate")}
                        class:activebutton={current == "Corporate"}
                        class="d-flex mx-2 py-2 border border-primary bg-light rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark">Corporate</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "Cocktail")}
                        class:activebutton={current == "Cocktail"}
                        class="d-flex mx-2 py-2 border border-primary bg-light rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark">Cocktail</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "Buffet")}
                        class:activebutton={current == "Buffet"}
                        class="d-flex mx-2 py-2 border border-primary bg-light rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark">Buffet</span>
                    </button>
                </li>
            </ul>
            <div class="tab-content">
                <div id="tab-1" class="tab-pane fade show p-0 active">
                    <div class="row g-4">
                        <div class="col-lg-12">
                            <div class="events-container">
                                {#each events as event}
                                    <img class={event.type == current ? "filtered" : current != "All" ? "unfiltered" : ""} src={"/img/" + event.image} alt="" />
                                {/each}
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<style>
    .events-container img {
        transition: width 0.3s ease-in-out;
    }
    .events-container img.unfiltered {
        width: 0px !important;
    }
    .events-container {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 10px;
    }
    .events-container img {
        width: 200px;
        border-radius: 10px;
        margin: auto;
    }
    .activebutton {
        background-color: #d4a762 !important;
    }

    ul {
        justify-content: center;
    }

    @media (max-width: 768px) {
        .events-container img {
            width: 100px;
        }
    }

    button {
        width: 100px;
    }
</style>
