<template>
	<div class="goods-container">
		<goods-top-box></goods-top-box>
		<goods-collocation></goods-collocation>
		<goods-accessories></goods-accessories>
		<goods-around></goods-around>
		<recommend></recommend>
		<hot-product></hot-product>
		<goods-content></goods-content>
		<video></video>
	</div>
</template>

<script>
import GoodsTopBox from './GoodsTopBox'
import GoodsCollocation from './GoodsCollocation'
import GoodsAccessories from './GoodsAccessories'
import GoodsAround from './GoodsAround'
import Recommend from './Recommend'
import HotProduct from './HotProduct'
import GoodsContent from './GoodsContent'
import Video from './Video'

export default {
	components: {
		'goods-top-box': GoodsTopBox,
		'goods-collocation': GoodsCollocation,
		'goods-accessories': GoodsAccessories,
		'goods-around': GoodsAround,
		'recommend': Recommend,
		'hot-product': HotProduct,
		'goods-content': GoodsContent,
		'video': Video
	}
}
</script>

<style>
.goods-container {
	width: 100%;
	height: auto;
	background: #f5f5f5;
	padding-bottom: 40px;
	position: relative;
	overflow: hidden;
}

.goods-container::before {
	content: '';
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	height: 400px;
	background: linear-gradient(135deg, rgba(255, 103, 0, 0.03) 0%, rgba(255, 255, 255, 0) 100%);
	pointer-events: none;
}

.goods-container::after {
	content: '';
	position: absolute;
	bottom: 0;
	right: 0;
	width: 500px;
	height: 500px;
	background: radial-gradient(circle, rgba(255, 103, 0, 0.02) 0%, rgba(255, 255, 255, 0) 70%);
	pointer-events: none;
}
</style>
