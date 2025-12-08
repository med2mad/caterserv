<script>
    import { flip } from "svelte/animate";
    import { fade } from "svelte/transition";

    let current = $state("All");
    let menu = $state([
        { title: "Tajiin", type: ["food", "main"], price: "20,00", image: "Moroccan-Lamb-Tagine-6.jpg" },
        { title: "Chicken", type: ["food", "main", "equipement"], price: "35,00", image: "ee8a1a90a2a1713989e69905ff17a431.jpg" },
        { title: "Table", type: ["equipement"], price: "30,00", image: "table3.jpeg" },
        { title: "Equipement", type: ["equipement"], price: "20,00", image: "equipement.jpg" },
        { title: "Drinks", type: ["equipement", "desert", "drink"], price: "10,00", image: "blog-2.jpg" },
        { title: "Sweets", type: ["food", "desert"], price: "10,00", image: "84555385_2461551284117904_1331631232617807872_n.jpg" },
        { title: "Table", type: ["equipement"], price: "30,00", image: "table4.jpeg" },
        { title: "Salade", type: ["food", "main"], price: "15,00", image: "images.jpg" },
        { title: "Bastila", type: ["desert", "food", "main"], price: "50,00", image: "84441088_2461551297451236_1433738994838929408_n - Copy.jpg" },
        { title: "Limonade", type: ["food", "drink", "desert"], price: "50,00", image: "soda.jpg" },
        { title: "Salade", type: ["food", "main"], price: "50,00", image: "salade_marocaine_traditionnel.jpg" },
        { title: "Equipement", type: ["equipement"], price: "50,00", image: "frn.jpg" },
    ]);

    let filtered = $derived(() => {
        if (current === "All") {
            return menu;
        } else {
            return menu.filter((item) => item.type.includes(current));
        }
    });
</script>

<div class="container-fluid menu bg-light py-6">
    <div class="container">
        <div class="text-center wow bounceInUp" data-wow-delay="0.1s">
            <small class="d-inline-block fw-bold text-dark text-uppercase bg-light border border-primary rounded-pill px-4 py-1 mb-3">Our Menu</small>
            <h1 class="display-5 mb-5">Most Popular Food in the World</h1>
        </div>
        <div class="tab-class text-center">
            <ul class="nav nav-pills d-inline-flex justify-content-center mb-5 wow bounceInUp" data-wow-delay="0.1s">
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "All")}
                        class:activebutton={current == "All"}
                        class="d-flex py-2 mx-2 border border-primary bg-white rounded-pill active"
                        data-bs-toggle="pill">
                        <span class="text-dark" style="width: 150px;">TOUS</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "main")}
                        class:activebutton={current == "main"}
                        class="d-flex py-2 mx-2 border border-primary bg-white rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark" style="width: 150px;">Food</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "desert")}
                        class:activebutton={current == "desert"}
                        class="d-flex py-2 mx-2 border border-primary bg-white rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark" style="width: 150px;">Drinks & Deserts</span>
                    </button>
                </li>
                <li class="nav-item p-2">
                    <button
                        onclick={() => (current = "equipement")}
                        class:activebutton={current == "equipement"}
                        class="d-flex py-2 mx-2 border border-primary bg-white rounded-pill"
                        data-bs-toggle="pill">
                        <span class="text-dark" style="width: 150px;">Equipement</span>
                    </button>
                </li>
            </ul>
            <div class="tab-content">
                <div id="tab-6" class="tab-pane fade show p-0 active">
                    <div class="row col-12 g-4">
                        {#each filtered() as item (item.image)}
                            <div class="col-6 col-md-4 wow bounceInUp" data-wow-delay="0.1s" animate:flip={{ duration: 300 }}>
                                <div class="menu-item d-flex align-items-center">
                                    <img style="width: 100px;height: 100px;" class="flex-shrink-0 img-fluid rounded-circle" src="img/{item.image}" alt="" />
                                    <div class="w-100 d-flex flex-column text-start ps-4">
                                        <div class="d-flex justify-content-between border-bottom border-primary pb-2 mb-2">
                                            <h4>{item.title}</h4>
                                            <h4 class="text-primary">{item.price}</h4>
                                        </div>
                                        <p class="mb-0">{item.description}</p>
                                    </div>
                                </div>
                            </div>
                        {/each}
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<style>
    .activebutton {
        background-color: #d4a762 !important;
    }
    .menu-item {
        flex-wrap: wrap;
    }
</style>
