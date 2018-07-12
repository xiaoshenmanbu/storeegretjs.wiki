var egret = window.egret;var __reflect = (this && this.__reflect) || function (p, c, t) {
    p.__class__ = c, t ? t.push(c) : t = [c], p.__types__ = p.__types__ ? t.concat(p.__types__) : t;
};
var __extends = this && this.__extends || function __extends(t, e) { 
 function r() { 
 this.constructor = t;
}
for (var i in e) e.hasOwnProperty(i) && (t[i] = e[i]);
r.prototype = e.prototype, t.prototype = new r();
};
var __awaiter = (this && this.__awaiter) || function (thisArg, _arguments, P, generator) {
    return new (P || (P = Promise))(function (resolve, reject) {
        function fulfilled(value) { try { step(generator.next(value)); } catch (e) { reject(e); } }
        function rejected(value) { try { step(generator["throw"](value)); } catch (e) { reject(e); } }
        function step(result) { result.done ? resolve(result.value) : new P(function (resolve) { resolve(result.value); }).then(fulfilled, rejected); }
        step((generator = generator.apply(thisArg, _arguments || [])).next());
    });
};
var __generator = (this && this.__generator) || function (thisArg, body) {
    var _ = { label: 0, sent: function() { if (t[0] & 1) throw t[1]; return t[1]; }, trys: [], ops: [] }, f, y, t, g;
    return g = { next: verb(0), "throw": verb(1), "return": verb(2) }, typeof Symbol === "function" && (g[Symbol.iterator] = function() { return this; }), g;
    function verb(n) { return function (v) { return step([n, v]); }; }
    function step(op) {
        if (f) throw new TypeError("Generator is already executing.");
        while (_) try {
            if (f = 1, y && (t = y[op[0] & 2 ? "return" : op[0] ? "throw" : "next"]) && !(t = t.call(y, op[1])).done) return t;
            if (y = 0, t) op = [0, t.value];
            switch (op[0]) {
                case 0: case 1: t = op; break;
                case 4: _.label++; return { value: op[1], done: false };
                case 5: _.label++; y = op[1]; op = [0]; continue;
                case 7: op = _.ops.pop(); _.trys.pop(); continue;
                default:
                    if (!(t = _.trys, t = t.length > 0 && t[t.length - 1]) && (op[0] === 6 || op[0] === 2)) { _ = 0; continue; }
                    if (op[0] === 3 && (!t || (op[1] > t[0] && op[1] < t[3]))) { _.label = op[1]; break; }
                    if (op[0] === 6 && _.label < t[1]) { _.label = t[1]; t = op; break; }
                    if (t && _.label < t[2]) { _.label = t[2]; _.ops.push(op); break; }
                    if (t[2]) _.ops.pop();
                    _.trys.pop(); continue;
            }
            op = body.call(thisArg, _);
        } catch (e) { op = [6, e]; y = 0; } finally { f = t = 0; }
        if (op[0] & 5) throw op[1]; return { value: op[0] ? op[1] : void 0, done: true };
    }
};
var End = (function (_super) {
    __extends(End, _super);
    function End() {
        var _this = _super.call(this) || this;
        _this.addEventListener(egret.Event.ADDED_TO_STAGE, _this.onAddToStage, _this);
        return _this;
    }
    End.prototype.onAddToStage = function (event) {
        egret.lifecycle.addLifecycleListener(function (context) {
            // custom lifecycle plugin
            context.onUpdate = function () {
            };
        });
        egret.lifecycle.onPause = function () {
            egret.ticker.pause();
        };
        egret.lifecycle.onResume = function () {
            egret.ticker.resume();
        };
        this.runGame().catch(function (e) {
            console.log(e);
        });
    };
    End.prototype.runGame = function () {
        return __awaiter(this, void 0, void 0, function () {
            var startBg, stageW, stageH, button, rank;
            return __generator(this, function (_a) {
                startBg = Utils.createBitmapByName("gameoverbg_png");
                this.addChild(startBg);
                stageW = this.stage.stageWidth;
                stageH = this.stage.stageHeight;
                startBg.width = stageW;
                startBg.height = stageH;
                button = Utils.createBitmapByName("backtohome_png");
                this.addChild(button);
                button.scaleX = 0.5;
                button.scaleY = 0.5;
                // button.width = stageW/5*2;
                // button.height =  stageH/12;
                button.anchorOffsetX = button.width / 2;
                button.anchorOffsetY = button.height / 2;
                button.x = stageW / 2;
                button.y = stageH / 20 * 15;
                button.touchEnabled = true;
                button.addEventListener(egret.TouchEvent.TOUCH_TAP, this.toHome, this);
                rank = Utils.createBitmapByName("again_png");
                this.addChild(rank);
                rank.scaleX = 0.5;
                rank.scaleY = 0.5;
                // rank.width = stageW/5*2;
                // rank.height =  stageH/12;
                rank.anchorOffsetX = rank.width / 2;
                rank.anchorOffsetY = rank.height / 2;
                rank.x = stageW / 2;
                rank.y = button.y + button.height / 4 * 3;
                rank.touchEnabled = true;
                rank.addEventListener(egret.TouchEvent.TOUCH_TAP, this.again, this);
                return [2 /*return*/];
            });
        });
    };
    End.prototype.toHome = function () {
        this.parent.addChild(new Start);
        this.removeFromParent();
    };
    End.prototype.again = function () {
        this.parent.addChild(new Game);
        this.removeFromParent();
    };
    /**把自己从父级删除*/
    End.prototype.removeFromParent = function (value) {
        if (value === void 0) { value = false; }
        var _parent = this.parent;
        if (_parent && _parent.contains(this)) {
            _parent.removeChild(this);
        }
        _parent = null;
    };
    return End;
}(egret.DisplayObjectContainer));
__reflect(End.prototype, "End");
var Game = (function (_super) {
    __extends(Game, _super);
    function Game() {
        var _this = _super.call(this) || this;
        _this._isLeft = false;
        _this._isTapTheFish = true;
        _this._prePoints = [new egret.Point(0, 0), new egret.Point(0, 0),
            new egret.Point(0, 0), new egret.Point(0, 0), new egret.Point(0, 0)];
        _this._isFly = false;
        _this._love = Utils.createBitmapByName("love_png");
        _this.addEventListener(egret.Event.ADDED_TO_STAGE, _this.onAddToStage, _this);
        return _this;
    }
    Game.prototype.onAddToStage = function (event) {
        egret.lifecycle.addLifecycleListener(function (context) {
            // custom lifecycle plugin
            context.onUpdate = function () {
            };
        });
        egret.lifecycle.onPause = function () {
            egret.ticker.pause();
        };
        egret.lifecycle.onResume = function () {
            egret.ticker.resume();
        };
        this.runGame().catch(function (e) {
            console.log(e);
        });
    };
    Game.prototype.runGame = function () {
        return __awaiter(this, void 0, void 0, function () {
            var result, userInfo;
            return __generator(this, function (_a) {
                switch (_a.label) {
                    case 0:
                        this.initParams();
                        this.createGameScene();
                        return [4 /*yield*/, RES.getResAsync("description_json")];
                    case 1:
                        result = _a.sent();
                        return [4 /*yield*/, platform.login()];
                    case 2:
                        _a.sent();
                        return [4 /*yield*/, platform.getUserInfo()];
                    case 3:
                        userInfo = _a.sent();
                        console.log(userInfo);
                        return [2 /*return*/];
                }
            });
        });
    };
    Game.prototype.initParams = function () {
        var stageW = this.stage.stageWidth;
        var stageH = this.stage.stageHeight;
        this._operationBegin = new egret.Point(stageW / 8, stageH / 5 * 4);
        this._operationEnd = new egret.Point(stageW / 8 * 7, stageH);
    };
    Game.prototype.createGameScene = function () {
        var sky = Utils.createBitmapByName("background_png");
        this.addChild(sky);
        var stageW = this.stage.stageWidth;
        var stageH = this.stage.stageHeight;
        sky.width = stageW;
        sky.height = stageH;
        var catData = RES.getRes("catwalk_json");
        var catTxtr = RES.getRes("catwalk_png");
        var mcFactory = new egret.MovieClipDataFactory(catData, catTxtr);
        this._cat = new egret.MovieClip(mcFactory.generateMovieClipData());
        this._cat.play(-1);
        this._cat.scaleX = -this._cat.scaleX;
        this.addChild(this._cat);
        var catWidth = this._cat.width;
        var catHeight = this._cat.height;
        this.initCatLocation();
        this._cat.anchorOffsetX = catWidth / 2;
        this._cat.anchorOffsetY = catHeight / 2;
        this._fishShadow = Utils.createBitmapByName("fishshadow_png");
        this._fishShadow.anchorOffsetX = this._fishShadow.width / 2;
        this._fishShadow.anchorOffsetY = this._fishShadow.height / 2;
        this._fishShadow.height = 40;
        this._fishShadow.width = 100;
        this._fishShadow.alpha = 0.6;
        this.addChild(this._fishShadow);
        this._fish = Utils.createBitmapByName("fish_png");
        this.addChild(this._fish);
        this._fish.anchorOffsetX = 50;
        this._fish.anchorOffsetY = 50;
        this._fish.height = 100;
        this._fish.width = 100;
        this._fish.touchEnabled = true;
        this._fish.addEventListener(egret.TouchEvent.TOUCH_BEGIN, this.touchBeginFish, this);
        this._fish.addEventListener(egret.TouchEvent.TOUCH_MOVE, this.touchMove, this);
        this._fish.addEventListener(egret.TouchEvent.TOUCH_END, this.touchEndFish, this);
        // let scoreLove = Utils.createBitmapByName("love_png");
        // scoreLove.x = 30;
        // scoreLove.y = 100;
        // scoreLove.scaleX = 1.5;
        // scoreLove.scaleY = 1.5;
        // this.addChild(scoreLove);
        this._board = Utils.createBitmapByName("board_png");
        this._board.anchorOffsetX = this._board.width / 2;
        this._board.anchorOffsetY = this._board.height / 2;
        this._board.x = this.stage.width / 2;
        this._board.y = this._board.height + 10;
        this.addChild(this._board);
        this.initScore();
        this.beginMoveCat();
        this.initFishLocation();
    };
    Game.prototype.initScore = function () {
        this._score = 0;
        this._scoreText = new egret.TextField();
        this._scoreText.y = this._board.y - 20;
        this._scoreText.x = this._board.x - 45;
        this._scoreText.textColor = 0x000000;
        this._scoreText.size = 30;
        this._scoreText.text = "LVL " + this._score.toString();
        if (!this.contains(this._scoreText)) {
            this.addChild(this._scoreText);
            return;
        }
    };
    Game.prototype.initFishLocation = function () {
        var a = this.stage.stageWidth / 2;
        var b = this.stage.stageHeight / 20 * 19;
        this._fish.x = a;
        this._fish.y = b;
        this._fish.scaleX = 0.8;
        this._fish.scaleY = 0.8;
        this._fishShadow.x = a;
        this._fishShadow.y = b + 50;
        this._fishShadow.scaleX = 0.2;
        this._fishShadow.scaleY = 0.2;
        // this.fishshadow.x = a;
        // this.fishshadow.y = b+3;
        // this.fishshadow.scaleX = 0.4;
        // this.fishshadow.scaleY = 0.4;
    };
    Game.prototype.initCatLocation = function () {
        this._cat.x = this.stage.stageWidth / 5;
        var randomY = Math.random();
        this._cat.y = this.stage.stageHeight / (1.8 + randomY * 2.2);
    };
    Game.prototype.beginMoveCat = function () {
        if (this._isLeft) {
            this._cat.scaleX = -this._cat.scaleX;
        }
        this._isLeft = false;
        var time = Math.random() * 1500 + 800;
        var stageW = this.stage.stageWidth;
        this._catTween = egret.Tween.get(this._cat, { loop: true });
        this._catTween.to({ x: stageW / 5 * 4 }, time).call(this.rollFish, this)
            .to({ x: stageW / 5 }, time).call(this.rollFish, this);
    };
    Game.prototype.rollFish = function () {
        this._cat.scaleX = -this._cat.scaleX;
        this._isLeft = !this._isLeft;
    };
    Game.prototype.touchBeginFish = function (e) {
        this._isTapTheFish = false;
    };
    Game.prototype.touchEndFish = function (e) {
        this._isTapTheFish = true;
        if (!this._isFly) {
            this.initFishLocation();
        }
    };
    Game.prototype.touchMove = function (e) {
        if (this._isTapTheFish) {
            return;
        }
        var x = this._fish.x = e.stageX;
        var y = this._fish.y = e.stageY;
        this._fishShadow.x = this._fish.x;
        this._fishShadow.y = this._fish.y + 50;
        //  if(x < this._operationBegin.x || y < this._operationBegin.y || x > this._operationEnd.x)
        if (y <= this._operationBegin.y) {
            this._isTapTheFish = true;
            var effectNumber = this.getEffectNumber();
            var deltaX = (x - this._prePoints[effectNumber].x) / (effectNumber + 1);
            var deltaY = (y - this._prePoints[effectNumber].y) / (effectNumber + 1);
            this.createWorld([deltaX, deltaY]);
            console.log(deltaX + ":::" + deltaY);
            this.addEventListener(egret.Event.ENTER_FRAME, this.run, this);
            this._isFly = true;
        }
        else {
            this._prePoints[4].x = this._prePoints[3].x;
            this._prePoints[4].y = this._prePoints[3].y;
            this._prePoints[3].x = this._prePoints[2].x;
            this._prePoints[3].y = this._prePoints[2].y;
            this._prePoints[2].x = this._prePoints[1].x;
            this._prePoints[2].y = this._prePoints[1].y;
            this._prePoints[1].x = this._prePoints[0].x;
            this._prePoints[1].y = this._prePoints[0].y;
            this._prePoints[0].x = x;
            this._prePoints[0].y = y;
        }
    };
    Game.prototype.getEffectNumber = function () {
        var pointLength = this._prePoints.length;
        for (var i = pointLength - 1; i >= 0; i--) {
            if (this._prePoints[i].x != 0 && this._prePoints[i].y != 0) {
                return i;
            }
        }
        return 0;
    };
    Game.prototype.createWorld = function (v) {
        var world = new p2.World();
        //world.sleepMode = p2.World.BODY_SLEEPING;
        world.gravity = [0, 5];
        this._world = world;
        //  this._fishBody = new p2.Body({
        //      velocity:[1,0]
        //  });
        this._fishBody = new p2.Body({
            //mass:1,
            //fixedRotation:true,
            velocity: v,
        });
        this._fishBody.position[0] = this._fish.x;
        this._fishBody.position[1] = this._fish.y;
        this._fishBody.displays = [this._fish];
        this._world.addBody(this._fishBody);
        //  this._fishshadowBody = new p2.Body({
        //     //mass:1,
        //         //fixedRotation:true,
        //         velocity:v,
        // });
        // this._fishshadowBody.position[0] = this._fish.x;
        // this._fishshadowBody.position[1] = this._fish.y;
        //  this._fishshadowBody.displays = [this._fishShadow];
        //  this._world.addBody(this._fishshadowBody);
    };
    Game.prototype.run = function () {
        this._world.step(1);
        this._world.bodies.forEach(function (b) {
            if (b.displays != null) {
                b.displays[0].x = b.position[0];
                b.displays[0].y = b.position[1];
            }
        });
        // this._fishShadow.x = this._fish.x;
        // this._fishShadow.y = this._fish.y + 3;
        var time = this._world.time;
        if (time <= 20) {
            this._fish.scaleX += 0.03;
            this._fish.scaleY += 0.03;
            this._fish.rotation += 30;
            this._fishShadow.scaleX += 0.025;
            this._fishShadow.scaleY += 0.025;
            this._fishShadow.alpha -= 0.02;
            this._fishShadow.x = this._fish.x;
            this._fishShadow.y = this._fish.y + time * 15;
            // this._fishBody.velocity = [this._fishBody.velocity[0],this._fishBody.velocity[1]+2];
        }
        else {
            this._fish.scaleX -= 0.04;
            this._fish.scaleY -= 0.04;
            this._fish.rotation += 30;
            this._fishShadow.scaleX -= 0.025;
            this._fishShadow.scaleY -= 0.025;
            this._fishShadow.alpha += 0.02;
            this._fishShadow.x = this._fish.x;
            this._fishShadow.y = this._fish.y + 300 - (time - 20) * 15;
            this._fishBody.velocity = [this._fishBody.velocity[0], this._fishBody.velocity[1] + 2];
        }
        // 游戏结束
        if (time == 40) {
            this.endThrow();
        }
    };
    Game.prototype.endThrow = function () {
        this.removeEventListener(egret.Event.ENTER_FRAME, this.run, this);
        egret.Tween.pauseTweens(this._cat);
        this._cat.stop();
        //console.log("111 size is w:" + this._cat.width + ",  h:" + this._cat.height);
        //console.log("111 position is x:" + this._cat.x + ",  y:" + this._cat.y);
        // let catX = this._cat.x;
        // let catY = this._cat.y;
        // let halfCatWidth = this._cat.width/2;
        // let halfCatHeight = this._cat.height/2;
        //console.log("222 position is x:" + this._cat.x + ",  y:" + this._cat.y);
        // var shp: egret.Shape = new egret.Shape();
        // shp.graphics.beginFill(0xff0000);
        // shp.graphics.drawRect(catX - halfCatWidth,catY - halfCatHeight,this._cat.width,this._cat.height);
        // shp.graphics.endFill();
        // shp.alpha = 0.3;
        // this.addChild(shp);
        if (this.isFeedTheCat()) {
            this._love.width = 40;
            this._love.height = 40;
            this.addChild(this._love);
            var catX = this._cat.x;
            var catY = this._cat.y;
            var halfCatWidth = this._cat.width / 2;
            var halfCatHeight = this._cat.height / 2;
            this._love.y = catY - halfCatHeight - this._love.height;
            if (this._isLeft) {
                this._love.x = catX - halfCatWidth;
            }
            else {
                this._love.x = catX + halfCatWidth - this._love.width;
            }
            var loveTween = egret.Tween.get(this._love, { loop: false });
            loveTween.to({ y: this._love.y - 50, scaleX: 1.2, scaleY: 1.2, alpha: 0.3 }, 1000).call(this.restart, this);
            console.log("Success!!!!!!!!!!!!");
        }
        else {
          wx.setUserCloudStorage({
            KVDataList: [{ key: 'score', value: this._score.toString() }],
            success: res => {
              console.log(res);
              // 让子域更新当前用户的最高分，因为主域无法得到getUserCloadStorage;
              let openDataContext = wx.getOpenDataContext();
              openDataContext.postMessage({
                type: 'updateMaxScore',
              });
            },
            fail: res => {
              console.log(res);
            }
          });

            this._world.time = 0;
            this.addEventListener(egret.Event.ENTER_FRAME, this.gameOver, this);
            console.log("Fail~~~~~~~~~~~~");
        }
    };
    Game.prototype.restart = function () {
        this._score++;
        //this._scoreText.text = this._score.toString();
        this._scoreText.text = "LVL " + this._score.toString();
        this.initFishLocation();
        this.initCatLocation();
        this.beginMoveCat();
        this._cat.play();
        if (this.contains(this._love)) {
            this.removeChild(this._love);
        }
        this._world.time = 0;
    };
    Game.prototype.isFeedTheCat = function () {
        var fishX = this._fish.x;
        var fishY = this._fish.y;
        var currentHalfFishWidth = this._fish.width / 2 * this._fish.scaleX;
        var currentHalfFishHeight = this._fish.height / 2 * this._fish.scaleY;
        console.log(this._fish.width);
        console.log(this._fish.scaleX);
        if (this.isInCat(fishX + currentHalfFishWidth, fishY + currentHalfFishHeight)) {
            return true;
        }
        if (this.isInCat(fishX + currentHalfFishWidth, fishY - currentHalfFishHeight)) {
            return true;
        }
        if (this.isInCat(fishX - currentHalfFishWidth, fishY + currentHalfFishHeight)) {
            return true;
        }
        if (this.isInCat(fishX - currentHalfFishWidth, fishY - currentHalfFishHeight)) {
            return true;
        }
        return false;
    };
    Game.prototype.isInCat = function (x, y) {
        if (this._cat.width / 2 < Math.abs(this._cat.x - x)) {
            return false;
        }
        if (this._cat.height / 2 < Math.abs(this._cat.y - y)) {
            return false;
        }
        return true;
    };
    Game.prototype.gameOver = function () {
        this._world.step(1);
        var time = this._world.time;
        if (time > 20 && this.parent != null) {
            this.removeEventListener(egret.Event.ENTER_FRAME, this.gameOver, this);
            this.parent.addChild(new End);
            this.removeFromParent();
        }
    };
    /**把自己从父级删除*/
    Game.prototype.removeFromParent = function (value) {
        if (value === void 0) { value = false; }
        var _parent = this.parent;
        if (_parent && _parent.contains(this)) {
            _parent.removeChild(this);
        }
        _parent = null;
    };
    return Game;
}(egret.DisplayObjectContainer));
__reflect(Game.prototype, "Game");
//////////////////////////////////////////////////////////////////////////////////////
//
//  Copyright (c) 2014-present, Egret Technology.
//  All rights reserved.
//  Redistribution and use in source and binary forms, with or without
//  modification, are permitted provided that the following conditions are met:
//
//     * Redistributions of source code must retain the above copyright
//       notice, this list of conditions and the following disclaimer.
//     * Redistributions in binary form must reproduce the above copyright
//       notice, this list of conditions and the following disclaimer in the
//       documentation and/or other materials provided with the distribution.
//     * Neither the name of the Egret nor the
//       names of its contributors may be used to endorse or promote products
//       derived from this software without specific prior written permission.
//
//  THIS SOFTWARE IS PROVIDED BY EGRET AND CONTRIBUTORS "AS IS" AND ANY EXPRESS
//  OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
//  OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
//  IN NO EVENT SHALL EGRET AND CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT,
//  INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
//  LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;LOSS OF USE, DATA,
//  OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//  LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
//  NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
//  EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
//
//////////////////////////////////////////////////////////////////////////////////////
var LoadingUI = (function (_super) {
    __extends(LoadingUI, _super);
    function LoadingUI() {
        var _this = _super.call(this) || this;
        _this.createView();
        return _this;
    }
    LoadingUI.prototype.createView = function () {
        this.textField = new egret.TextField();
        this.addChild(this.textField);
        this.textField.y = 300;
        this.textField.width = 480;
        this.textField.height = 100;
        this.textField.textAlign = "center";
    };
    LoadingUI.prototype.onProgress = function (current, total) {
        this.textField.text = "Loading..." + current + "/" + total;
    };
    return LoadingUI;
}(egret.Sprite));
__reflect(LoadingUI.prototype, "LoadingUI", ["RES.PromiseTaskReporter"]);
//////////////////////////////////////////////////////////////////////////////////////
//
//  Copyright (c) 2014-present, Egret Technology.
//  All rights reserved.
//  Redistribution and use in source and binary forms, with or without
//  modification, are permitted provided that the following conditions are met:
//
//     * Redistributions of source code must retain the above copyright
//       notice, this list of conditions and the following disclaimer.
//     * Redistributions in binary form must reproduce the above copyright
//       notice, this list of conditions and the following disclaimer in the
//       documentation and/or other materials provided with the distribution.
//     * Neither the name of the Egret nor the
//       names of its contributors may be used to endorse or promote products
//       derived from this software without specific prior written permission.
//
//  THIS SOFTWARE IS PROVIDED BY EGRET AND CONTRIBUTORS "AS IS" AND ANY EXPRESS
//  OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
//  OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
//  IN NO EVENT SHALL EGRET AND CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT,
//  INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
//  LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;LOSS OF USE, DATA,
//  OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
//  LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
//  NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
//  EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
//
//////////////////////////////////////////////////////////////////////////////////////
var Main = (function (_super) {
    __extends(Main, _super);
    function Main() {
        var _this = _super.call(this) || this;
        _this.addEventListener(egret.Event.ADDED_TO_STAGE, _this.onAddToStage, _this);
        return _this;
    }
    Main.prototype.onAddToStage = function (event) {
        egret.lifecycle.addLifecycleListener(function (context) {
            // custom lifecycle plugin
            context.onUpdate = function () {
            };
        });
        egret.lifecycle.onPause = function () {
            egret.ticker.pause();
        };
        egret.lifecycle.onResume = function () {
            egret.ticker.resume();
        };
        this.runGame().catch(function (e) {
            console.log(e);
        });
    };
    Main.prototype.runGame = function () {
        return __awaiter(this, void 0, void 0, function () {
            var result, _a;
            return __generator(this, function (_b) {
                switch (_b.label) {
                    case 0: return [4 /*yield*/, this.loadResource()];
                    case 1:
                        _b.sent();
                        this.createGameScene();
                        return [4 /*yield*/, RES.getResAsync("description_json")
                            //this.startAnimation(result);
                        ];
                    case 2:
                        result = _b.sent();
                        //this.startAnimation(result);
                        return [4 /*yield*/, platform.login()];
                    case 3:
                        //this.startAnimation(result);
                        _b.sent();
                        _a = Main;
                        return [4 /*yield*/, platform.getUserInfo()];
                    case 4:
                        _a._userInfo = _b.sent();
                        console.log(Main._userInfo);
                        return [2 /*return*/];
                }
            });
        });
    };
    Main.prototype.loadResource = function () {
        return __awaiter(this, void 0, void 0, function () {
            var loadingView, e_1;
            return __generator(this, function (_a) {
                switch (_a.label) {
                    case 0:
                        _a.trys.push([0, 3, , 4]);
                        loadingView = new LoadingUI();
                        this.stage.addChild(loadingView);
                        return [4 /*yield*/, RES.loadConfig("resource/default.res.json", "resource/")];
                    case 1:
                        _a.sent();
                        return [4 /*yield*/, RES.loadGroup("preload", 0, loadingView)];
                    case 2:
                        _a.sent();
                        this.stage.removeChild(loadingView);
                        return [3 /*break*/, 4];
                    case 3:
                        e_1 = _a.sent();
                        console.error(e_1);
                        return [3 /*break*/, 4];
                    case 4: return [2 /*return*/];
                }
            });
        });
    };
    /**
     * 创建游戏场景
     * Create a game scene
     */
    Main.prototype.createGameScene = function () {
        this.addChild(new Start);
    };
    return Main;
}(egret.DisplayObjectContainer));
__reflect(Main.prototype, "Main");
var DebugPlatform = (function () {
    function DebugPlatform() {
    }
    DebugPlatform.prototype.getUserInfo = function () {
        return __awaiter(this, void 0, void 0, function () {
            return __generator(this, function (_a) {
                return [2 /*return*/, { nickName: "username" }];
            });
        });
    };
    DebugPlatform.prototype.login = function () {
        return __awaiter(this, void 0, void 0, function () {
            return __generator(this, function (_a) {
                return [2 /*return*/];
            });
        });
    };
    return DebugPlatform;
}());
__reflect(DebugPlatform.prototype, "DebugPlatform", ["Platform"]);
if (!window.platform) {
    window.platform = new DebugPlatform();
}
var Start = (function (_super) {
    __extends(Start, _super);
    function Start() {
        var _this = _super.call(this) || this;
        _this.addEventListener(egret.Event.ADDED_TO_STAGE, _this.onAddToStage, _this);
        return _this;
    }
    Start.prototype.onAddToStage = function (event) {
        egret.lifecycle.addLifecycleListener(function (context) {
            // custom lifecycle plugin
            context.onUpdate = function () {
            };
        });
        egret.lifecycle.onPause = function () {
            egret.ticker.pause();
        };
        egret.lifecycle.onResume = function () {
            egret.ticker.resume();
        };
        this.runGame().catch(function (e) {
            console.log(e);
        });
    };
    Start.prototype.runGame = function () {
        return __awaiter(this, void 0, void 0, function () {
            var startBg, stageW, stageH, button, rank;
            return __generator(this, function (_a) {
                startBg = Utils.createBitmapByName("welcomepage_png");
                this.addChild(startBg);
                stageW = this.stage.stageWidth;
                stageH = this.stage.stageHeight;
                startBg.width = stageW;
                startBg.height = stageH;
                button = Utils.createBitmapByName("startbtn_png");
                this.addChild(button);
                button.scaleX = 0.5;
                button.scaleY = 0.5;
                // button.width = stageW/5*2;
                // button.height =  stageH/8;
                button.anchorOffsetX = button.width / 2;
                button.anchorOffsetY = button.height / 2;
                button.x = stageW / 2;
                button.y = stageH / 4 * 3;
                button.touchEnabled = true;
                button.addEventListener(egret.TouchEvent.TOUCH_TAP, this.begin, this);
                rank = Utils.createBitmapByName("rank_png");
                this.addChild(rank);
                rank.scaleX = 0.5;
                rank.scaleY = 0.5;
                // rank.width = stageW/4;
                // rank.height =  stageH/15;
                rank.anchorOffsetX = rank.width / 2;
                rank.anchorOffsetY = rank.height / 2;
                rank.x = stageW / 2;
                rank.y = button.y + button.height / 2;
                rank.touchEnabled = true;
                rank.addEventListener(egret.TouchEvent.TOUCH_TAP, this.showRange, this);
                return [2 /*return*/];
            });
        });
    };
    Start.prototype.begin = function () {
        this.parent.addChild(new Game);
        this.removeFromParent();
    };
    /**把自己从父级删除*/
    Start.prototype.removeFromParent = function (value) {
        if (value === void 0) { value = false; }
        var _parent = this.parent;
        if (_parent && _parent.contains(this)) {
            _parent.removeChild(this);
        }
        _parent = null;
    };
    Start.prototype.showRange = function () {
        var bitmapdata = new egret.BitmapData(window["sharedCanvas"]);
        bitmapdata.$deleteSource = false;
        var texture = new egret.Texture();
        texture._setBitmapData(bitmapdata);
        this.range = new egret.Bitmap(texture);
        this.range.width = this.stage.stageWidth / 2;
        this.range.height = this.stage.stageHeight / 2;
        this.addChild(this.range);

        // var headUrl = Main._userInfo.avatarUrl;
        // var name = Main._userInfo.nickName;
        

        egret.startTick(function (timeStarmp) {
            egret.WebGLUtils.deleteWebGLTexture(bitmapdata.webGLTexture);
            bitmapdata.webGLTexture = null;
            return false;
        }, this);
    };
    return Start;
}(egret.DisplayObjectContainer));
__reflect(Start.prototype, "Start");
var Utils = (function () {
    function Utils() {
    }
    /**
     * 根据name关键字创建一个Bitmap对象。name属性请参考resources/resource.json配置文件的内容。
     * Create a Bitmap object according to name keyword.As for the property of name please refer to the configuration file of resources/resource.json.
     */
    Utils.createBitmapByName = function (name) {
        var result = new egret.Bitmap();
        var texture = RES.getRes(name);
        result.texture = texture;
        return result;
    };
    return Utils;
}());
__reflect(Utils.prototype, "Utils");
;window.Main = Main;