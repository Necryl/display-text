<script lang="ts">
	import { browser } from '$app/environment';
	import { flushSync, tick } from 'svelte';

	const MIN_FONT_PX = 16;
	const MAX_FONT_PX = 1200;
	const PRECISION_PX = 0.5;
	const SAMPLE_TEXT = ' ';

	let text = $state('Tap to edit');
	let isEditing = $state(false);
	let fittedFontPx = $state(64);
	let measureWidthPx = $state(0);
	let measureFontPx = $state(MIN_FONT_PX);
	let verticalPadPx = $state(0);
	let renderText = $derived(text.length > 0 ? text : SAMPLE_TEXT);

	let viewportEl = $state<HTMLDivElement | null>(null);
	let fitBoxEl = $state<HTMLDivElement | null>(null);
	let measureEl = $state<HTMLDivElement | null>(null);
	let editorEl = $state<HTMLTextAreaElement | null>(null);

	let fitRaf = 0;

	function scheduleFit() {
		if (!browser) return;
		if (fitRaf) cancelAnimationFrame(fitRaf);
		fitRaf = requestAnimationFrame(() => {
			fitRaf = 0;
			fitFontSize();
		});
	}

	function fitFontSize() {
		if (!fitBoxEl || !measureEl) return;

		const fitTarget = editorEl ?? fitBoxEl;
		const availableWidth = fitTarget.clientWidth;
		const availableHeight = fitTarget.clientHeight;
		if (availableWidth <= 0 || availableHeight <= 0) return;

		measureWidthPx = availableWidth;

		let low = MIN_FONT_PX;
		let high = MAX_FONT_PX;

		while (high - low > PRECISION_PX) {
			const mid = (low + high) / 2;
			measureFontPx = mid;
			flushSync();

			const fitsHeight = measureEl.scrollHeight <= availableHeight + 1;
			const fitsWidth = measureEl.scrollWidth <= availableWidth + 1;

			if (fitsHeight && fitsWidth) {
				low = mid;
			} else {
				high = mid;
			}
		}

		fittedFontPx = Math.max(MIN_FONT_PX, Math.floor(low));
		measureFontPx = fittedFontPx;
		flushSync();

		const contentHeight = measureEl.scrollHeight;
		verticalPadPx = Math.max(0, Math.floor((availableHeight - contentHeight) / 2));
	}

	async function enterEditMode(placeCaretAtEnd: boolean) {
		if (isEditing) return;
		isEditing = true;
		await tick();
		editorEl?.focus();
		if (placeCaretAtEnd && editorEl) {
			editorEl.setSelectionRange(editorEl.value.length, editorEl.value.length);
		}
	}

	function exitEditMode() {
		if (!isEditing) return;
		isEditing = false;
		editorEl?.blur();
	}

	function handleViewportClick(event: MouseEvent) {
		if (isEditing) {
			exitEditMode();
			return;
		}

		const clickedEditor = event.target === editorEl;
		void enterEditMode(!clickedEditor);
	}

	function handleEditorKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			event.preventDefault();
			exitEditMode();
		}
	}

	function handleViewportKeydown(event: KeyboardEvent) {
		if (event.key === 'Enter' || event.key === ' ') {
			event.preventDefault();
			if (isEditing) {
				exitEditMode();
				return;
			}

			void enterEditMode(true);
			return;
		}

		if (event.key === 'Escape' && isEditing) {
			event.preventDefault();
			exitEditMode();
		}
	}

	function handleTextInput() {
		void tick().then(() => {
			scheduleFit();
		});
	}

	$effect(() => {
		if (!browser || !viewportEl) return;

		const observer = new ResizeObserver(() => {
			scheduleFit();
		});

		observer.observe(viewportEl);
		if (fitBoxEl) observer.observe(fitBoxEl);

		return () => {
			observer.disconnect();
		};
	});

	$effect(() => {
		if (!browser) return;

		const onResize = () => {
			scheduleFit();
		};

		window.addEventListener('resize', onResize, { passive: true });
		window.addEventListener('orientationchange', onResize, { passive: true });
		scheduleFit();

		return () => {
			window.removeEventListener('resize', onResize);
			window.removeEventListener('orientationchange', onResize);
		};
	});
</script>

<div
	class="viewport"
	role="button"
	tabindex="0"
	aria-label="Fullscreen text surface"
	bind:this={viewportEl}
	onclick={handleViewportClick}
	onkeydown={handleViewportKeydown}
>
	<div class="fit-box" bind:this={fitBoxEl} aria-hidden="true"></div>

	<div class="editor-frame">
		<textarea
			bind:this={editorEl}
			bind:value={text}
			autocapitalize="off"
			autocomplete="off"
			spellcheck="false"
			class="text-surface"
			class:is-display={!isEditing}
			onclick={(event) => {
				if (!isEditing) return;
				event.stopPropagation();
			}}
			onkeydown={handleEditorKeydown}
			oninput={handleTextInput}
			style:font-size={`${fittedFontPx}px`}
			style:padding-top={`${verticalPadPx}px`}
			style:padding-bottom={`${verticalPadPx}px`}
		></textarea>
	</div>

	<div
		class="measure"
		bind:this={measureEl}
		style:width={`${measureWidthPx}px`}
		style:font-size={`${measureFontPx}px`}
		aria-hidden="true"
	>
		{renderText}
	</div>
</div>

<style>
	.viewport {
		position: fixed;
		inset: 0;
		background: #000;
		color: #fff;
		touch-action: manipulation;
		user-select: none;
		-webkit-user-select: none;
	}

	.fit-box,
	.editor-frame {
		position: absolute;
		inset: clamp(14px, 3.5vw, 28px);
	}

	.editor-frame {
		padding: clamp(12px, 3vw, 22px);
	}

	.text-surface {
		width: 100%;
		height: 100%;
		margin: 0;
		padding-inline: 0;
		display: block;
		resize: none;
		overflow: hidden;
		border: 0;
		outline: none;
		background: #000;
		color: #fff;
		font-family: ui-sans-serif, system-ui, sans-serif;
		font-weight: 700;
		line-height: 1.04;
		text-align: center;
		white-space: pre-wrap;
		overflow-wrap: anywhere;
		word-break: break-word;
	}

	.text-surface.is-display {
		caret-color: transparent;
	}

	.measure {
		position: absolute;
		left: 0;
		top: 0;
		visibility: hidden;
		pointer-events: none;
		white-space: pre-wrap;
		overflow-wrap: anywhere;
		word-break: break-word;
		line-height: 1.04;
		font-family: ui-sans-serif, system-ui, sans-serif;
		font-weight: 700;
	}
</style>
