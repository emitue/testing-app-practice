# testing-app-practice

## 概要

COACHTECH 教材 Tutorial 10-5「テスト　ハンズオン演習」で作成した成果物です。

- テストファイルを作成し
  sail artisan make:test UserTest
- RefreshDatabaseを記述
- テストの実行
  sail artisan test
- QueryExceptionを追加

## 使用技術

- PHP 8.x
- Laravel 10.x
- PHPUnit（テスト）
- Eloquent / Factory

## 学んだこと

- use App\Models\User;の記入漏れ
- QueryExceptionの追加・記述方法

## 操作確認

- sail artisan test --filter UserTest を実行
