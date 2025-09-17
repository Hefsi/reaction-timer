<template>
 <p>Reaction time is {{ score }} ms</p>
 <p class="rank">{{ rank }}</p>
</template>

<script>
export default {
    props: ['score'],
    data(){
        return{
            rank: null
        }
    },

    mounted(){
        if( this.score < 2500 ){
            this.rank = "its good!"
        }
        else if( this.score < 4000 ){
            this.rank = "very good!"
        }
        else{
            this.rank = "excellent!"
        }
    }

}
</script>

<style>
.rank{
    font-size: 1.4em;
    color: #0faf87;
    font-weight: bold;
}
</style>