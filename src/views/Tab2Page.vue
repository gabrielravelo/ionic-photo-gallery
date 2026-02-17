<template>
    <ion-page>
        <ion-header>
            <ion-toolbar>
                <ion-title>Photo Gallery</ion-title>
            </ion-toolbar>
        </ion-header>
        <ion-content :fullscreen="true">
            <ion-header collapse="condense">
                <ion-toolbar>
                    <ion-title size="large">Photo Gallery</ion-title>
                </ion-toolbar>
            </ion-header>

            <ion-grid>
                <ion-row>
                    <ion-col
                        size="6"
                        :key="photo.filepath"
                        v-for="photo in photos"
                    >
                        <ion-img :src="photo.webviewPath" @click="showActionSheet(photo)"></ion-img>
                    </ion-col>
                </ion-row>
            </ion-grid>

            <ion-fab vertical="bottom" horizontal="center" slot="fixed">
                <ion-fab-button @click="addNewToGallery()">
                    <ion-icon :icon="camera"></ion-icon>
                </ion-fab-button>
            </ion-fab>

            <!-- <ExploreContainer name="Tab 2 page" /> -->
        </ion-content>
    </ion-page>
</template>

<script setup lang="ts">
import { camera, trash, close } from "ionicons/icons";
import {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonFab,
    IonFabButton,
    IonIcon,
    IonGrid,
    IonRow,
    IonCol,
    IonImg,
    actionSheetController,
} from "@ionic/vue";

import type { UserPhoto } from "@/composables/usePhotoGallery";
import { usePhotoGallery } from "@/composables/usePhotoGallery";

const { addNewToGallery, photos, deletePhoto } = usePhotoGallery();

const showActionSheet = async (photo: UserPhoto) => {
    const actionSheet = await actionSheetController.create({
        header: "Photos",
        buttons: [
            {
                text: "Delete",
                role: "destructive",
                icon: trash,
                handler: () => {
                    deletePhoto(photo);
                },
            },
            {
                text: "Cancel",
                icon: close,
                role: "cancel",
                handler: () => {
                    // Nothing to do, action sheet is automatically closed
                },
            },
        ],
    });
    await actionSheet.present();
};
// import ExploreContainer from "@/components/ExploreContainer.vue";
</script>
